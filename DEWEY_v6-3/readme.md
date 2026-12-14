# DEWEY v6 (D(E)W(E)Y) — diffusion MRI preprocessing and scalar-map pipeline

DEWEY is a Python/Bash pipeline for preprocessing and modelling multi-block diffusion-weighted imaging (DWI) data. It was written for the SWEEP2 study (repeated within-subject DWI over two sessions, three consecutive acquisition blocks per session) and is used to quantify spatiotemporal scanner signal drift and its effect on DTI, DKI/MSDKI and NODDI scalar maps.

The main notebook (`DEWEY_v6-01-03.ipynb`) does **not** process images itself. It generates one Bash script per subject and session (`sub-XX_ses-YY_<suffix>.sh`), which is then executed serially or in parallel. Each processing step is switched on or off with a flag, and each step writes to its own folder.

> **Status.** Research code, tailored to one data set. Several blocks are explicitly study-specific and hard-coded (paths, subject lists, acquisition orders, volume indices).
---
---

## Repository layout

```
DEWEY_v6-3/
├── DEWEY_v6-01-03.ipynb              Main notebook: generates and launches the per-subject Bash scripts
├── COREG_SMOOTHING_Preprocessing.ipynb   Visual check of scalar maps and T1w masks; checks that all
│                                     transforms, MNI-space and smoothed maps exist
├── signal_drift.py                   Spatiotemporal signal drift correction (Hansen et al., 2018)
├── Plot_SIgnal_Drift.py              b=0 signal before/after drift correction
├── MP-PCA_denoise.py                 MP-PCA denoising (DIPY) with optional Rician noise rectification
├── MP-PCA_denoise_Mrtrix3.py         MP-PCA denoising (MRtrix3 dwidenoise) on complex data,
│                                     with optional noise rectification
├── DKI_compute.py                    DKI and MSDKI scalar maps (DIPY)
├── NODDI_compute.py                  NODDI scalar maps (AMICO)
├── EDDY_RMS.py                       Plots of eddy movement RMS values
├── RMS_movement_plots.py             Plots of topup/eddy motion parameters (translations, rotations)
├── HomeMadeSlicesDir.py              slicesdir-like PNG collages, one per b-shell
├── Tensor_plot.py                    slicesdir-like PNG collage and voxel-intensity histogram of a scalar map
├── PAR_POOL.sh                       Parallel runner (Bash), local workstation
├── PAR_POOL_comfrey.sh               Parallel runner (Bash), compute server ("comfrey")
├── config/                           FSL acquisition-parameter and index files, gradient table
└── radme.md                          (empty; superseded by this file)
```

---

## Study design assumed by the pipeline

DEWEY expects one DWI acquisition per session that is split into three consecutive blocks, **A**, **B** and **C**, bracketed by reversed-phase-encoded (PA) b=0 volumes:

```
PA → AP (A) → AP (B) → AP (C) → PA
```

- The merged AP/PA sequence contains about 380 volumes (A: 0–126, B: 127–253, C: 254–381 in the notebook's index convention).
- The PA volumes provide the opposite-phase-encoding b=0 images for `topup` and are removed afterwards (`mrconvert … -coord 3 6:end`, "noPA") before signal drift correction and model fitting.
- Diffusion-weighted shells include b=0 and b=1000 s/mm²; the DTI fit uses the b=0/b=1000 shells only (`dwiextract -shells 0,1000`).
- The order in which the three blocks were acquired differs between participants. The notebook defines two orders, `vp_ABC` and `vp_BCA`, and selects the matching `acqparams`/`index` files for each group. Two participants (sub-08 ses-01 and sub-23 ses-02) have a deviating order and are handled with the `*_A1/B1/C1` files (see [Configuration files](#configuration-files)).
- Magnitude **and** phase images are required for denoising (MP-PCA on complex data).
- A T1-weighted image from `ses-02` is used as the anatomical reference for both sessions.

---

## Directory conventions

The notebook assumes a BIDS-like project with one folder per step under `derivatives/<sub>/<ses>/dwi/`:

```
<prj_path>/
├── rawdata/sub-XX/ses-YY/
└── derivatives/
    └── sub-XX/
        ├── ses-02/anat/
        │   ├── brain-extraction/        sub-XX_ses-02_desc-brain_t1w.nii.gz
        │   └── resample-2mm/            T1w brain and brain mask resampled to 2 mm
        └── ses-YY/dwi/
            ├── prep/            merged PA/AP magnitude and phase images, bvals, bvecs
            ├── denoise/         complex image, denoised image, noise map, QA
            ├── gibbs_ring/      Gibbs-corrected images, per-block (A/B/C) segments
            ├── topup/           topup output, unwarped b=0 images
            ├── eddy/            eddy-corrected images, rotated bvecs, brain masks
            ├── signal_drift/    drift-corrected images, correction fields, residuals
            ├── coreg/           DWI→T1w transforms and resampled data
            ├── index/{Tensor,Kurtosis,Noddi,FreeWater}/   scalar maps in native/T1w space
            └── index2MNI/       scalar maps in MNI space (+ Smoothing/ with 4 and 6 mm kernels)
```

Per-subject logs are written to `<script>/LOGs/sub-XX_ses-YY-LOGs/`; the log folder must exist before a step is run, otherwise that subject is skipped with a message.

---

## Pipeline overview

| # | Step (flag in notebook) | Tool | Main output |
|---|---|---|---|
| 1 | Preparation (`do_prep`) | MRtrix3 | merged PA/AP image, bvals/bvecs |
| 2 | MP-PCA denoising (`do_denoise`) | MRtrix3 `dwidenoise` on complex data | denoised magnitude, noise map |
| 3 | Gibbs ring removal (`do_gibbsring`) | MRtrix3 `mrdegibbs` | `…_denoised_degibbs_ABC` |
| 4 | Extraction of A/B/C sets (`do_makesets`) | MRtrix3 `mrconvert -coord 3` | one image per block |
| 5 | Susceptibility distortion (`do_topup`) | FSL `topup` | field estimate, unwarped b=0 |
| 6 | Eddy currents and motion (`do_eddy`) | FSL `eddy` (CUDA) | `…_dwi_eddy_corrected_{A,B,C}` |
| 7 | Coregistration of A/B/C to T1w (2 mm) and merge | ANTs, FSL, MRtrix3 | `…_ABC_noPA2T1w` |
| 8 | Signal drift correction (`do_signaldrift`) | `signal_drift.py` | `…_signal-drift_*_corr` |
| 9 | DTI (`do_dtifit`) | FSL `dtifit` | FA, MD, V1, V3, tensor |
| 10 | Coregistration of scalar maps to MNI/HCPex (`do_coreg`) | ANTs | `…2MNI`, `…2MNI-HCPex` |
| 11 | Smoothing (`do_smoothing`) | FSL `fslmaths` | 4 mm and 6 mm smoothed maps |

Steps 9–14 exist in two variants. The **per-block** variant processes A, B and C separately and is the basis for comparisons between blocks (e.g., A vs. C). The **merged (ABC)** variant coregisters each block to T1w space, concatenates them with `mrcat`, and runs drift correction and model fitting on the full ~380-volume series.

---

## Step-by-step description

### 1. Preparation
`dwiextract -bzero` pulls the b=0 volumes from each PA run; PA and AP runs are then merged into the sequence `PA → AP → PA`, with bvals/bvecs merged accordingly. The merged data are converted with `mrconvert -fslgrad` once as a consistency check, because MRtrix3 reports misaligned gradient tables. QA collages are written with `HomeMadeSlicesDir.py`. This block is study-specific and must be rewritten for a different acquisition. An older version of it is kept in the notebook (marked *OLD*).

### 2. Denoising (MP-PCA on complex data)
1. The phase image is rescaled to radians with `mrcalc <phase> pi <phase_range> -div -mul` (a range of 4096 for Siemens-style phase data); the result should lie in [−π, π] and is logged with `mrstats`.
2. Magnitude and phase are combined into a complex image with `mrcalc -polar`.
3. `dwidenoise` is run on the complex data and the noise map is saved (`-noise`).
4. The magnitude of the denoised image is taken (`mrcalc -abs`).
5. QA images: the residual (original magnitude − denoised) and the residual normalised by the square root of the noise map.

Denoising is run per block group (1st PA + 1st AP; 2nd AP; 3rd AP + 4th PA) to avoid mixing blocks that are affected by different motion (for example from saliva sampling during the session), and the pieces are merged afterwards. Two standalone alternatives are provided (`MP-PCA_denoise.py`, `MP-PCA_denoise_Mrtrix3.py`), both with optional Rician noise-floor rectification (see [Standalone scripts](#standalone-scripts)).

### 3. Gibbs ring correction
`mrdegibbs` is applied to the denoised image. The residual (input − output) is saved and visualised.

### 4. Extraction of A/B/C
The Gibbs-corrected image is split into the three blocks with `mrconvert -coord 3 <start>:<end>`, exporting matching FSL gradient files. The shell structure of each block is logged (`mrinfo -shell_size`, `-shell_bvalues`, `-shell_indices`) as a sanity check.

### 5. Topup
b=0 volumes of each block (including the PA volumes) are extracted and passed to `topup` with the `b02b0.cnf` configuration. The `acqparams` file depends on the block order of the participant (`vp_ABC` or `vp_BCA`, see above). Translation and rotation estimates (`*_movpar.txt`) are plotted with `RMS_movement_plots.py`.

### 6. Eddy
A brain mask is derived from the mean unwarped b=0 image with `bet -R -f <f> -g <g> -m`. `eddy_cuda10.2` is then run with:

```
--flm=quadratic --slm=linear --dont_peas --residuals --verbose --estimate_move_by_susceptibility
```

together with the matching `--acqp` and `--index` files. Motion parameters and restricted-movement RMS are plotted with `RMS_movement_plots.py` and `EDDY_RMS.py`.

### 8. Coregistration and merge (ABC variant)
Each block's FA map is registered to the 2 mm T1w brain (`antsRegistrationSyN.sh -t a`). The DWI volumes are split (`fslsplit`), transformed volume-wise with `antsApplyTransforms -n BSpline`, and merged again (`fslmerge`). The blocks are concatenated with `mrcat` (A, B, C; the output file must be the last argument) and exported as NIfTI with the corresponding rotated bvecs and bvals.

### 9. Spatiotemporal signal drift correction
Implemented in `signal_drift.py` following Hansen et al. (2018). The model is fitted on the b=0 volumes only and then applied to all volumes:

1. Intensities are normalised voxel-wise by the mean b=0 signal; voxels with zero b=0 signal are dropped from the fit.
2. A polynomial in space (x, y, z, with interaction terms) and time (volume index) is built; `-order 1` gives a first-order and `-order 2` (default) a second-order polynomial.
3. Parameters are estimated by iteratively reweighted least squares with a Tukey bisquare weight function (tuning constant 4.685, robust scale from the median absolute residual / 0.6745, leverage-adjusted residuals), for at most 15 iterations or until the relative change of the scale is below 10⁻³.
4. The inverse of the fitted drift field is applied to the whole series (`Y · 100 / fit`), so corrected data are expressed relative to the voxel-wise mean b=0 signal, scaled by 100.

Outputs (`<outbase>` is passed with `-o`):

| File | Content |
|---|---|
| `<outbase>_corr.nii.gz` | drift-corrected 4D series |
| `<outbase>_corrfield.nii.gz` | estimated relative drift field (relative to the first volume) |
| `<outbase>_resid.nii.gz` | residuals of the b=0 fit |
| `<outbase>.json` | fitted polynomial coefficients (`p`) |

The b=0 signal before and after correction is plotted with `Plot_SIgnal_Drift.py`. 

### 10. DTI
`dwiextract -shells 0,1000` selects the b=0/b=1000 volumes of the drift-corrected data, and `dtifit -k … -m <mask> -r <bvecs> -b <bvals> --save_tensor -V` fits the tensor. FA and MD are saved as `…_corr_FA.nii` and `…_corr_MD.nii`; QA collages are generated automatically.

### 11. DKI and MSDKI
`DKI_compute.py` fits MSDKI (mean signal diffusivity and kurtosis) and DKI (mean kurtosis, DKI-derived MD and FA) with DIPY. DKI uses the constrained weighted least squares fit (`CWLS`) by default; MK is clipped to [0, 3].

### 12. NODDI
`NODDI_compute.py` fits NODDI with AMICO. Defaults are `dPar = 1.1 × 10⁻³ mm²/s` (grey matter; use 1.7 × 10⁻³ for white matter) and `dIso = 3.0 × 10⁻³ mm²/s`. The notebook runs NODDI inline (not as a Bash script) for the main (ABC) sequence.

### 13. Coregistration to MNI and HCPex
Scalar maps are transformed to the MNI152 2 mm brain with `antsApplyTransforms -n BSpline`, chaining the T1w→MNI warp, the T1w→MNI linear transform and (for the per-block variant) the FA→T1w affine. The same chain is run for the HCPex atlas space. Output names end in `2MNI` and `2MNI-HCPex`.

### 14. Smoothing
Smoothing is performed by using nilearn

---

## Standalone scripts

All scripts have a command-line interface (`-h` for details). Not all of them are included in OHBM poster

### `signal_drift.py`
```bash
python3.12 signal_drift.py -i <dwi.nii.gz> -bval <file.bval> -o <outbase> -roi <mask.nii.gz> [-order 1|2]
```
`-roi` is mandatory. The input must be a 4D series containing b=0 volumes (PA volumes removed).

### `Plot_SIgnal_Drift.py`
```bash
python3.12 Plot_SIgnal_Drift.py --pre <dwi_before.nii> --post <dwi_after.nii.gz> \
    --bval <file.bval> --bvec <file.bvec> --mask <mask.nii> --out <fig.png> --subjid <sub-XX_ses-YY>
```
Extracts the b=0 volumes (b ≤ 50 s/mm²) before and after correction and plots the percent change relative to the first b=0 volume.

### `MP-PCA_denoise_Mrtrix3.py`
```bash
python3.12 MP-PCA_denoise_Mrtrix3.py -i <mag.nii.gz> -p <phase.nii.gz> -m <mask.nii.gz> \
    --bval <file.bval> --bvec <file.bvec> -o <prefix> [--do_rect] [--nthreads 18]
```
Runs `dwidenoise` on complex data. With `--do_rect`, `dwidenoise` is run a second time on the highest-b shell to obtain a noise sigma map, and the denoised magnitude is rectified as `sqrt(max(S² − (π/2)·σ², 0))`. Outputs: `<prefix>_denoised`, `<prefix>_noise` and, with rectification, `<prefix>_noise_floor_est`. Requires MRtrix3 on the `PATH`.

### `MP-PCA_denoise.py`
Same interface, DIPY implementation of MP-PCA.



### QA and plotting utilities
| Script | Purpose |
|---|---|
| `HomeMadeSlicesDir.py` | PNG collage of every second axial slice for each b-shell (±50 s/mm² tolerance); only slices with > 100 non-zero voxels; intensity scaled per volume. Without bval/bvec, a 3D image or the first volume is shown. |
| `Tensor_plot.py` | Same collage for a scalar map (typically MD) plus a histogram of non-zero voxel intensities; no fixed intensity range, adjust if needed. |
| `RMS_movement_plots.py` | Translations and rotations from `topup` (`*_movpar.txt`) and `eddy` (`*.eddy_parameters`). |
| `EDDY_RMS.py` | Eddy movement RMS (`*.eddy_movement_rms`, `*.eddy_restricted_movement_rms`). |

---


## Running the pipeline

1. **Edit the configuration cell** of `DEWEY_v6-01-03.ipynb`:
   - `prj_path`, `script`, `fsl_path`, subject list `vps`, `sessions`, `APs`;
   - step flags: `do_prep`, `do_denoise`, `do_gibbsring`, `do_makesets`, `do_topup`, `do_eddy`, `do_bias`, `do_signaldrift`, `do_dtifit`, `do_kurtosis`, `do_noddi`, `do_freewater`, `do_coreg`, `do_smoothing`;
   - `vp_ABC` / `vp_BCA` (block order per participant).
2. **Generate the Bash scripts** by running the cells of the steps you need. Scripts are written to `<script>/DEWEY_v6/bash/`. If a script already exists the notebook prompts for confirmation.
3. **Check progress** with the status cell ("Check preprocessing steps"), which builds a participant × step matrix of existing outputs.
4. **Execute the scripts.**
   - From the notebook (last cell): `joblib.Parallel` with the `threading` backend, `N_PPOOL` workers, one job per participant and session.
   - From the shell: edit `SCRIPT`, `VPS`, `SESSIONS`, `N_PPOOL` and the script suffix in `PAR_POOL.sh` (or `PAR_POOL_comfrey.sh`) and run `bash PAR_POOL.sh`. Jobs are launched in the background and capped at `N_PPOOL`; failures are reported as "Try again".
5. **Inspect QA output**: `HomeMadeSlicesDir` collages, noise and residual maps, motion plots, drift plots.

For group-level analysis, load `…_corr_{FA,MD}2MNI{4mm,6mm}.nii` from `index2MNI/Smoothing/` (see the interaction analysis in the accompanying GLM script).

---

## Adapting DEWEY to another data set

1. Rewrite the preparation block so that it outputs a merged `PA → AP… → PA` magnitude/phase series with matching bvals and bvecs.
2. Replace the volume indices used to split A/B/C (`0:126`, `127:253`, `254:381`) with the block boundaries of your protocol, or skip splitting if you have a single block.
3. Generate `acqparams` and `index` files that match your phase-encoding directions, readout time and volume order; remove the `vp_ABC` / `vp_BCA` logic if all participants share one order.
4. Update the shell selection for DTI (`-shells 0,1000`) and the model-specific parameters (NODDI `dPar`, `dIso`; DKI fit method).
5. Set `-roi` for `signal_drift.py` to a brain mask of the matching space and number of volumes, and choose the polynomial order (`-order 1` for short series).
6. Replace the template paths (MNI, HCPex) and transforms in the coregistration cells.
