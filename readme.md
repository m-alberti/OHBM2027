Ohbm 2027 - Extensive Material & Methods 

# In-vivo
## Study design: 
Diffusion MRI analysis of acute stress effects on brain microstructure, based on the SWEEP study.
Data were acquired in the SWEEP study. The original design combines a stressogenic stimulation (MAST) and a placebo condition, each interleaved with multishell dMRI acquisitions.
43 participants were scanned twice within the same afternoon. The order of MAST-stress and MAST-placebo was counterbalanced across participants to prevent scanner-related and design-related bias.
Acquisition parameters are available in Acqparams/In-Vivo_Acquisition_parameters.pdf.

## Inclusion and exclusion criteria
Inclusion criteria were right-handedness, age between 18 and 35 years, fluency in English, non-smokers, a body mass index (BMI) between 20 and 25 kg/m². Participants were excluded in case of color blindness, participation in a memory study within the previous week or in any study with similar content, regular medication (except oral contraceptives), hormonal disorders, acute illness or infection in the four weeks prior to the experiment, surgery in the previous two months, psychiatric disorders (e.g., severe depression, bipolar disorder, psychosis, obsessive-compulsive or tic disorders), neurological disorders (e.g., epilepsy, Parkinson's disease, multiple sclerosis, stroke, meningitis), cardiac, respiratory or vascular diseases, and head injuries (except diagnosed concussion more than three months earlier).
MRI-specific exclusion criteria were claustrophobia, particular sensitivity to noise, inability to lie completely still on the back throughout the examination, and any contraindication related to metal parts in or on the body: pacemaker, artificial heart valves, metal plates, screws, nails or surgical clips, joint or other prostheses, cerebrospinal fluid shunt, insulin pump, inner ear implants, any other active or passive implant, metal splinters (including in the eye), tattoos or permanent makeup, work in a metalworking industry, and non-removable metal objects or electronics. Retainers smaller than 4 cm and removable piercings were accepted. Female participants were additionally excluded in case of an intrauterine device, pregnancy or breastfeeding.

## Sequence
The multishell dMRI sequence comprises five b-values, organized into three independent acquisitions (T1, T2, T3). In the original study design these were interleaved with hormonal measurements. Each acquisition contains 1212 independent, non-overlapping volumes.

<img width="1071" height="389" alt="image" src="https://github.com/user-attachments/assets/fc33bac6-b19a-401f-8462-add51b1aa3ff" />
<img width="545" height="251" alt="image" src="https://github.com/user-attachments/assets/9975feca-62c6-4a1e-8ef3-08281a41768f" />

## Preprocessing
<img width="811" height="231" alt="image" src="https://github.com/user-attachments/assets/f514e608-d976-46a9-9b39-2b71299546bf" />

Preprocessing was performed with an in-house pipeline based on MRtrix3 and FSL. ANTs was used for dMRI → T1w and dMRI → MNI coregistration. The full pipeline is available for download in DEWEY_v6-3.

T1, T2 and T3 are merged in acquisition order, with interleaved AP-PA phase-encoding polarities. Magnitude and phase images are combined to reconstruct complex data, and MRtrix3 denoising is performed in the complex domain.
Gibbs ringing removal was performed with MRtrix3 Gibbs ringing correction. T1, T2 and T3 are split after Gibbs correction. Susceptibility distortion correction (TOPUP), eddy current and motion correction (eddy), and signal drift correction are then run separately on each set. 
This prevents motion and signal drift occurring between sessions from biasing the results.

<img width="2460" height="1171" alt="image" src="https://github.com/user-attachments/assets/811bfe59-fbb6-46e5-970e-a65e476e6427" />

After signal drift correction, the data follow two parallel routes.

Route A: scalar maps first, then registration
The diffusion tensor is fitted on each individual set (only mean diffusivity, MD, is used in this project).
MD maps are coregistered to MNI space by combining the linear dMRI → T1w transformation with the nonlinear T1w → FSL MNI transformation.

Route B: registration first, then scalar maps
T1, T2 and T3 are coregistered to T1w space. The linear transformation is applied to each individual volume with MRtrix3, so that the b-vectors are rotated accordingly.
The sets are merged into the full sequence, the diffusion tensor model is fitted, and MD maps are obtained.
MD maps are coregistered to MNI space.

All scalar maps in MNI space were smoothed with a 6 mm kernel using Nilearn.

## Statistical analysis

Voxel-wise statistical analysis was performed in MNI space with Nilearn, using `SecondLevelModel` from `nilearn.glm.second_level` to fit a second-level general linear model (GLM) on the smoothed MD maps.


# Phantom 
## Phantom measurements

Scanner-induced signal drift was characterized under controlled conditions using two identical in-house head-shaped glass phantoms.

### Phantom composition

Each phantom was filled with 4.5 L of the following solution:

| Component | Concentration |
|---|---|
| Phosphate-buffered saline (PBS) | solvent |
| Dotarem (gadoterate meglumine) | 0.136 mM |
| Agar-agar | 2.445% |
| Dowicil (preservative) | 0.1% |

### Scanner conditions

Two phantoms were used so that the scanner could be heated up without compromising the diffusion properties of the phantom under analysis, and so that all measurements were run under the same conditions.

- **Running condition:** the scanner was heated by repeatedly acquiring the same protocol for about 1 h 30 min on the "conditioning" phantom. It was then replaced by the "conditioned" phantom immediately before the analyzed dataset was acquired. Data from the conditioning phantom were analyzed to quantify the heating effect on the model solution (see the supplementary material).
- **Idle condition:** the "conditioned" phantom was measured directly, without pre-heating, after the scanner had been idle for at least 12 h.

<img width="1086" height="461" alt="image" src="https://github.com/user-attachments/assets/44a73825-8aaa-42a6-b217-1109f0dcaee5" />

MRI protocol parameters can be found in: Acqparams/Phantom_running_idle_DWI_protocl.pdf

## Preprocessing
DWI data were minimally processed by correcting susceptibility-induced distortions (FSL topup) and eddy currents. Signal drift correction was not performed, since the sequence is shorter than 8 minutes and does not include interspersed b=0 volumes. The DTI model was fitted in diffusion space with FSL dtifit, and the resulting scalar maps were coregistered to a population template built by using MRtrix3.
