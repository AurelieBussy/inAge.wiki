## SPM-Based Preprocessing Documentation
This documentation provides a step-by-step guide for the first phase of preprocessing using SPM (Statistical Parametric Mapping). The goal is to prepare neuroimaging data for analysis by performing two critical steps: bias field correction and tissue class segmentation. These steps ensure high-quality data for further processing.

### 1. Bias Field Correction
**Purpose:** Correct for scanner inhomogeneities that cause spatially varying intensities in MRI images, which can obscure true tissue contrasts.

**What is it?** Bias field correction removes low-frequency intensity variations caused by imperfections in the MRI scanner hardware or acquisition process. These variations can make segmentation and registration inaccurate if not corrected.

**Why is it necessary?**
Ensures uniform intensity across the image.
Improves the accuracy of tissue classification during segmentation.
Facilitates consistent comparison across subjects or sessions.
How is it done in SPM? SPM uses algorithms to estimate and correct the bias field:

It models the intensity variations as a smooth, low-frequency field.
This field is subtracted from the image, resulting in corrected intensities.
Output: A bias-corrected image with homogeneous intensity distribution across the brain.

### 2. Tissue Class Segmentation
**Purpose:** Assign each voxel in the brain image to one of six tissue classes to facilitate further anatomical or functional analysis.

**What is it?** Tissue segmentation is the process of classifying brain voxels into predefined tissue types based on their intensity and spatial information. SPM segments the brain into the following tissue classes:

* Gray Matter (GM): Neuronal cell bodies
* White Matter (WM): Myelinated axons.
* Cerebrospinal Fluid (CSF): Fluid surrounding the brain and spinal cord.
* Bone: Skull and other dense structures.
* Soft Tissue: Non-brain soft tissue (e.g., skin, muscles).
* Background: Non-tissue areas (e.g., air).

**Why is it necessary?**
Enables the creation of tissue-specific masks for further analysis.
Improves accuracy of normalization and registration steps.
Provides information about the distribution of brain tissue types (e.g., GM and WM volumes).

**How is it done in SPM?**
Intensity Clustering: SPM uses a mixture of Gaussian models to classify voxels based on intensity distributions.
Spatial Priors: It incorporates probabilistic anatomical priors (e.g., templates) to refine classifications based on voxel location.
Output:
Segmented images for each tissue class.
Probability maps showing the likelihood of each voxel belonging to a specific tissue type.
Key Benefits of These Steps
Improved image quality and consistency across datasets.
Enhanced precision in downstream analyses like normalization, registration, and statistical testing.
Enables meaningful comparisons across subjects or groups in neuroimaging studies.

### 3. SPM GUI Instructions 
Navigate to: SPM -> Spatial -> Segment.

In the segmentation window:
* Select the input MRI image (e.g., your_image.nii).
* Confirm the Tissue Probability Map (TPM) file path is set to the default (e.g., TPM.nii).

Configure Tissue Outputs:
* Enable Native Tissue Class Images (default: c1_image.nii, c2_image.nii, etc.).
* Optionally, enable Dartel Imported Maps if you plan to use Dartel for advanced normalization.
* Leave the warping options (affine regularization, MRF cleanup) at default settings unless you have specific needs.
* Click Run.

### 4. Code to automate tissue class segmentation in MATLAB:

```% Specify the input image
matlabbatch{1}.spm.spatial.preproc.channel.vols = {'/path/to/your_image.nii,1'};
matlabbatch{1}.spm.spatial.preproc.channel.biasreg = 0.001; % Regularization
matlabbatch{1}.spm.spatial.preproc.channel.biasfwhm = 60;   % Bias FWHM
matlabbatch{1}.spm.spatial.preproc.channel.write = [0 1];   % Save bias field only

% Tissue classes (Gray Matter, White Matter, etc.)
% Gray Matter
matlabbatch{1}.spm.spatial.preproc.tissue(1).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,1'};
matlabbatch{1}.spm.spatial.preproc.tissue(1).ngaus = 1;
matlabbatch{1}.spm.spatial.preproc.tissue(1).native = [1 0];
matlabbatch{1}.spm.spatial.preproc.tissue(1).warped = [0 0];

% White Matter
matlabbatch{1}.spm.spatial.preproc.tissue(2).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,2'};
matlabbatch{1}.spm.spatial.preproc.tissue(2).ngaus = 1;
matlabbatch{1}.spm.spatial.preproc.tissue(2).native = [1 0];
matlabbatch{1}.spm.spatial.preproc.tissue(2).warped = [0 0];

% CSF
matlabbatch{1}.spm.spatial.preproc.tissue(3).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,3'};
matlabbatch{1}.spm.spatial.preproc.tissue(3).ngaus = 2;
matlabbatch{1}.spm.spatial.preproc.tissue(3).native = [1 0];
matlabbatch{1}.spm.spatial.preproc.tissue(3).warped = [0 0];

% Bone
matlabbatch{1}.spm.spatial.preproc.tissue(4).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,4'};
matlabbatch{1}.spm.spatial.preproc.tissue(4).ngaus = 3;
matlabbatch{1}.spm.spatial.preproc.tissue(4).native = [0 0];
matlabbatch{1}.spm.spatial.preproc.tissue(4).warped = [0 0];

% Soft Tissue
matlabbatch{1}.spm.spatial.preproc.tissue(5).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,5'};
matlabbatch{1}.spm.spatial.preproc.tissue(5).ngaus = 4;
matlabbatch{1}.spm.spatial.preproc.tissue(5).native = [0 0];
matlabbatch{1}.spm.spatial.preproc.tissue(5).warped = [0 0];

% Background (Air)
matlabbatch{1}.spm.spatial.preproc.tissue(6).tpm = {'/mnt/HDD1/USERS_DATAS/aurelie/spm12/tpm/TPM.nii,6'};
matlabbatch{1}.spm.spatial.preproc.tissue(6).ngaus = 2;
matlabbatch{1}.spm.spatial.preproc.tissue(6).native = [0 0];
matlabbatch{1}.spm.spatial.preproc.tissue(6).warped = [0 0];

% Warping options
matlabbatch{1}.spm.spatial.preproc.warp.mrf = 1;       % Markov Random Field cleanup
matlabbatch{1}.spm.spatial.preproc.warp.cleanup = 1;   % Warp cleanup
matlabbatch{1}.spm.spatial.preproc.warp.reg = [0 0.001 0.5 0.05 0.2]; % Affine regularization
matlabbatch{1}.spm.spatial.preproc.warp.affreg = 'mni'; % MNI space
matlabbatch{1}.spm.spatial.preproc.warp.fwhm = 0;      % Smoothing
matlabbatch{1}.spm.spatial.preproc.warp.samp = 3;      % Sampling distance
matlabbatch{1}.spm.spatial.preproc.warp.write = [0 0]; % Do not save deformation fields
matlabbatch{1}.spm.spatial.preproc.warp.vox = NaN;     % Default voxel size
matlabbatch{1}.spm.spatial.preproc.warp.bb = [NaN NaN NaN NaN NaN NaN]; % Default bounding box

% Run the job
spm_jobman('run', matlabbatch);```
