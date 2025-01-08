# MPRAGE and FLAIR

## Bias field correction & segmentation

This step was performed in **MATLAB** using **SPM12**. The goal is to obtain a bias free MPRAGE and FLAIR. Additionally, we save the probability maps of the GM, WM and CSF, which will be used to mask the brain and remove the skull/background. 

The code used is the following for MPRAGE : 

``` matlab
% % Load the MPRAGE file to be processed
matlabbatch{1}.spm.spatial.preproc.channel.vols = {[strcat(MPRAGE_file_dir, MPRAGE_file)]};

% Bias field correction: Regularization parameter
% Controls how aggressive the bias correction should be. 
% Lower values (e.g., 0.001) are more aggressive, removing more intensity inhomogeneities.
matlabbatch{1}.spm.spatial.preproc.channel.biasreg = 0.001;

% Bias field correction: Smoothing parameter (FWHM in mm)
% Defines the smoothness of the bias field. Higher values (e.g., 60mm) produce smoother results.
matlabbatch{1}.spm.spatial.preproc.channel.biasfwhm = 60;

% Specify whether to save outputs:
% [0 1] - Do not save the bias field image, but save the corrected image.
matlabbatch{1}.spm.spatial.preproc.channel.write = [0 1];

% Tissue segmentation: Gray Matter (GM)
% Use the first tissue probability map (TPM.nii,1) for gray matter.
matlabbatch{1}.spm.spatial.preproc.tissue(1).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,1'};
% Specify the number of Gaussian distributions for tissue modeling (e.g., 1 for GM).
matlabbatch{1}.spm.spatial.preproc.tissue(1).ngaus = 1;
% Output native-space tissue probability map (1) and do not create a modulated version (0).
matlabbatch{1}.spm.spatial.preproc.tissue(1).native = [1 0];
% Do not output warped versions of this tissue map.
matlabbatch{1}.spm.spatial.preproc.tissue(1).warped = [0 0];

% Tissue segmentation: White Matter (WM)
matlabbatch{1}.spm.spatial.preproc.tissue(2).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,2'};
matlabbatch{1}.spm.spatial.preproc.tissue(2).ngaus = 1;
matlabbatch{1}.spm.spatial.preproc.tissue(2).native = [1 0];
matlabbatch{1}.spm.spatial.preproc.tissue(2).warped = [0 0];

% Tissue segmentation: Cerebrospinal Fluid (CSF)
matlabbatch{1}.spm.spatial.preproc.tissue(3).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,3'};
matlabbatch{1}.spm.spatial.preproc.tissue(3).ngaus = 2;
matlabbatch{1}.spm.spatial.preproc.tissue(3).native = [1 0];
matlabbatch{1}.spm.spatial.preproc.tissue(3).warped = [0 0];

% Additional tissues (optional): Skull, Soft Tissue, and Background
% These can be skipped or set to default (no outputs), depending on analysis needs.
matlabbatch{1}.spm.spatial.preproc.tissue(4).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,4'};
matlabbatch{1}.spm.spatial.preproc.tissue(4).ngaus = 3;
matlabbatch{1}.spm.spatial.preproc.tissue(4).native = [0 0];
matlabbatch{1}.spm.spatial.preproc.tissue(4).warped = [0 0];

% Warp parameters:
% Controls cleanup, registration to MNI space, and sampling.
matlabbatch{1}.spm.spatial.preproc.warp.mrf = 1; % Apply Markov Random Field cleanup
matlabbatch{1}.spm.spatial.preproc.warp.cleanup = 1; % Light cleanup of misclassified voxels
matlabbatch{1}.spm.spatial.preproc.warp.reg = [0 0.001 0.5 0.05 0.2]; % Affine and non-linear registration
matlabbatch{1}.spm.spatial.preproc.warp.affreg = 'mni'; % Align to MNI space
matlabbatch{1}.spm.spatial.preproc.warp.write = [0 0]; % Do not save deformation fields

```

Similarly, for the FLAIR images, we ran : 

``` matlab
% Preprocess FLAIR: Load the file
matlabbatch{2}.spm.spatial.preproc.channel.vols = {[strcat(FLAIR_file_dir, FLAIR_file)]};

% Bias field correction parameters (same as MPRAGE)
matlabbatch{2}.spm.spatial.preproc.channel.biasreg = 0.001;
matlabbatch{2}.spm.spatial.preproc.channel.biasfwhm = 60;
matlabbatch{2}.spm.spatial.preproc.channel.write = [0 1];

% Tissue segmentation: Gray Matter (GM)
matlabbatch{2}.spm.spatial.preproc.tissue(1).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,1'};
matlabbatch{2}.spm.spatial.preproc.tissue(1).ngaus = 1;
matlabbatch{2}.spm.spatial.preproc.tissue(1).native = [1 0];
matlabbatch{2}.spm.spatial.preproc.tissue(1).warped = [0 0];

% Tissue segmentation: White Matter (WM)
matlabbatch{2}.spm.spatial.preproc.tissue(2).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,2'};
matlabbatch{2}.spm.spatial.preproc.tissue(2).ngaus = 1;
matlabbatch{2}.spm.spatial.preproc.tissue(2).native = [1 0];
matlabbatch{2}.spm.spatial.preproc.tissue(2).warped = [0 0];

% Tissue segmentation: CSF
matlabbatch{2}.spm.spatial.preproc.tissue(3).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,3'};
matlabbatch{2}.spm.spatial.preproc.tissue(3).ngaus = 2;
matlabbatch{2}.spm.spatial.preproc.tissue(3).native = [1 0];
matlabbatch{2}.spm.spatial.preproc.tissue(3).warped = [0 0];
```

Example of original vs bias free MPRAGE and FLAIR
![](Figure_bias_field_segment_MPRAGE.png)

## Patch-based denoising

Following bias field correction, the MPRAGE and FLAIR images are denoised using CAT12's Spatial Adaptive Non-Local Means (SANLM) filter. This method sharpens anatomical details without losing biological intensity variations (Manjón et al., 2010).


```matlab
% Denoise the bias-corrected MPRAGE
matlabbatch{3}.spm.tools.cat.tools.sanlm.data = {[strcat(MPRAGE_file_dir, 'm', MPRAGE_file)]};
% Data type for processing (16-bit images)
matlabbatch{3}.spm.tools.cat.tools.sanlm.spm_type = 16;
% Prefix for the output file
matlabbatch{3}.spm.tools.cat.tools.sanlm.prefix = 'sanlm_';
% Optional suffix for file naming
matlabbatch{3}.spm.tools.cat.tools.sanlm.suffix = '';
% Intensity limits for noise filtering (e.g., 100 for normal intensity range)
matlabbatch{3}.spm.tools.cat.tools.sanlm.intlim = 100;
% Noise model: Set to 0 for Gaussian noise
matlabbatch{3}.spm.tools.cat.tools.sanlm.rician = 0;
% Handle NaN or infinite values
matlabbatch{3}.spm.tools.cat.tools.sanlm.replaceNANandINF = 1;
matlabbatch{3}.spm.tools.cat.tools.sanlm.nlmfilter.optimized.NCstr = -Inf;
```

``` matlab 
matlabbatch{4}.spm.tools.cat.tools.sanlm.data = {[strcat(FLAIR_file_dir, 'm', FLAIR_file)]};
    matlabbatch{4}.spm.tools.cat.tools.sanlm.spm_type = 16;
    matlabbatch{4}.spm.tools.cat.tools.sanlm.prefix = 'sanlm_';
    matlabbatch{4}.spm.tools.cat.tools.sanlm.suffix = '';
    matlabbatch{4}.spm.tools.cat.tools.sanlm.intlim = 100;
    matlabbatch{4}.spm.tools.cat.tools.sanlm.rician = 0;
    matlabbatch{4}.spm.tools.cat.tools.sanlm.replaceNANandINF = 1;
    matlabbatch{4}.spm.tools.cat.tools.sanlm.nlmfilter.optimized.NCstr = -Inf;
```

Example of biased free FLAIR vs denoised biased free FLAIR
![](https://github.com/AurelieBussy/WMH_project/blob/635ec5e2fd36832eb89f6bf76db50f16a4beaed1/Figure_denoising_FLAIR.png)

