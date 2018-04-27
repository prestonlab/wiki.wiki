# ROIs in functional space

* transform_anat2func.py - after standard preprocessing has been run, will transform anatomical images to functional space
* anat_rois.py - creates standard anatomical ROI masks based on FreeSurfer output (calls roi_freesurfer.sh and croi_freesurfer.sh)
* roi_freesurfer.sh and croi_freesurfer.sh - make lots of anatomical masks from an aparc+aseg.nii.gz file

# Making a custom template space
* build_template.sh - make custom template from your anatomical images
  * for MPRAGE, use brain-extracted images. Place all included subject images in one directory, set image_prefix to some string that is the same at the start of all images.
* antsRegistrationSyN.sh - transform template into MNI space using nonlinear registration
* antsApplyTransforms - using transformations calculated in previous step, calculate affine-registered template in MNI space. This provides a good target for registering individual subjects to a template. It will have coordinates that are close to MNI coordinates, but slightly different since an affine registration is used.

To register individual subjects to template space, can use something like bender_anat2template.py.

# Transforming level 1 FEAT results to template space

* transform_level1.py - using transformations previously calculated, will transform functional-space FEAT results to template space. Original results are backed up to a directory called native. 
  * revert_level1_reg.sh - script to revert a FEAT directory that has been transformed to template space using transform_level1.py back to native space. This can be useful if transforming to a different template space, or for saving disk space by deleting the large template-space files once they are no longer needed (e.g. if level 2 analysis has been run).
