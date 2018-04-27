# Pipelines
## setup_subject.py
### Steps
* get data from XNAT (not used anymore)
* DICOM to NIfTI conversion, file organization
* motion correction
* brain extraction
* QA
* fieldmap processing
* DTI topup and QA
* FreeSurfer

## FEAT preprocessing
### Steps
* motion correction
* unwarping and registration to anatomical scans
* brain extraction
* spatial smoothing and temporal filtering
* registration to standard anatomical space

## FAT preprocessing

This is based on setup_subject.py and FEAT, with some modifications:
* bias field correction using ANTS is always run before running any registration, to improve robustness
* almost all registration is done using ANTS instead of the FSL tools like flirt and fnirt
  * exceptions are mcflirt (used for motion correction) and unwarping (the initial estimate is determined using flirt's boundary-based registration, which is then refined using ANTS)
* nonlinear registration instead of rigid registration is used in some cases
  * functional images co-registration
  * co-registering structural scans acquired on separate days
* brain extraction is based on FreeSurfer results instead of bet

Most steps have a script that runs a relatively generic version. In a couple cases, only a Bender-specific version has really been developed. One barrier is that specific file names are often assumed within a given script, so it may take some modification to get working.

### Presentations
* Overview of preprocessing (lab meeting 2017-11-17)
  * [slides](https://www.dropbox.com/s/vt1d7o5nw3ctfg1/preproc1.pdf?dl=0)
  * [screen recording](https://www.dropbox.com/s/gl25hoj9h8yf316/preproc1.mov?dl=0)

### Steps
* DICOM to NIfTI conversion - convert_dicom.py
* rename image files to standard names - experiment-specific; e.g. bender_clean_subj.py. Also see rename_func.sh
* preprocess BOLD timeseries - prep_bold_run.sh
  * bias field correction using ANTS
  * motion correction using mcflirt
  * basic brain extraction using bet
  * timeseries quality assurance and motion scrubbing with fmriqa.py. The outputs of this are used later for GLM nuisance regressors
* co-register anatomical scans and average - see merge_anat.sh and bender_reg_days.py
* FreeSurfer standard reconstruction - run_freesurfer.sh
* convert FreeSurfer results to NIfTI - convert_freesurfer.py
* register FreeSurfer results to original spaces (only necessary if multiple highres scans) - reg_freesurfer.py
* prepare fieldmaps - prep_fieldmap.py
  * bias correct magnitude image
  * register to the highres image
  * mask the magnitude image
  * run fsl_prepare_fieldmap
* register a functional scan to the highres structural and unwarp - epi_reg_run.py
* apply motion correction, unwarping, and co-registration to raw BOLD images, then correct for average bias field - reg_unwarp_bold_run.py
  * uses transformation parameters calculated in previous steps of the pipeline
* smooth functional data and apply highpass temporal filtering - smooth_susan
  * instead of the smoothing used by fslmaths, uses susan, which attempts to preserve edges in the image such as the edge of the brain. This is similar to the smoothing used by FEAT, but it uses an explicit mask for improved robustness to signal dropout.

After the preceding steps, the functional data will be ready for timeseries modeling through FEAT or betaseries.py (for extracting beta series estimates).

### Files
```bash
$STUDYDIR/$SUBJECTID/
  anatomy/ # images in original structural space
    highresX.nii.gz # MPRAGE image (X=1,2,etc. one per scan collected)
    highres.nii.gz # average MPRAGE image
    coronalX.nii # coronal image (X=1,2,etc. one per scan collected)
    coronal.nii.gz # average coronal image
    $SUBJECTID/ # FreeSurfer (FS) results
    orig.nii.gz # highres volume from FS output
    aparc+aseg.nii.gz # anatomical labels from FS
    brainmask.nii.gz # brain mask (based on FS output)
    orig_brain.nii.gz # highres volume from FS output, brain extracted
    wm.nii.gz # white matter mask
    ctx.nii.gz # cortex mask
    b_gray.nii.gz # gray matter mask
    bbreg/ # images that have been registered to functional space
    antsreg/ # images that have been registered to template space
  behav/ # behavioral data. Currently no standard specified
  BOLD/ # EPI functional scans. One directory for each scan
    study_1/ # study phase run 1
      bold.nii.gz # raw EPI data
      bold_cor.nii.gz # individual volumes corrected for bias field
      bold_cor_mcf.par # motion correction parameters
      bold_cor_mcf.cat # transformations for motion correction
      bold_cor_mcf_avg.nii.gz # average of bias- and motion-corrected volumes
      bold_mcf.nii.gz # motion corrected without bias correction (used for QA)
      bold_mcf_avg.nii.gz # average of motion-corrected volumes
      bold_mcf_avg_cor.nii.gz # bias-corrected average
      bold_mcf_brain.nii.gz # motion- and bias-corrected average, with brain extracted (used for QA)
      bold_reg.nii.gz # raw data motion corrected, unwarped, registered
      QA/ # quality assurance information (used for GLMs)
        confound.txt # matrix to use for regressors of no interest in GLM
        QA_report.pdf # summary of motion correction, SNR, etc.
      fm/ # fieldmap-based unwarping
    antsreg/ # ANTS-based registration information
      transforms/ # transformations to co-register functional scans
        test_5-refvol_0GenericAffine.mat # affine transform from ANTS
        test_5-refvol_0GenericAffine.txt # same, but older format
        test_5-refvol_1Warp.nii.gz # non-linear transform
        test_5-refvol_1InverseWarp.nii.gz # non-linear inverse transform
        test_5-refvol.mat # affine transform in FSL format
      data/ # functional scans aligned to the reference scan
        study_1.nii.gz # preprocessed functional data for study phase run 1
  fieldmap/ # fieldmap images; one per scan (X=1,2,etc.)
    fieldmap_magX.nii.gz # magnitude image of fieldmap X
    fieldmap_phaseX.nii.gz # phase image
    fieldmap_mag_corX.nii.gz # bias-corrected magnitude image (for registration)
    fieldmap_mag_brainX.nii.gz # brain extraction based on highres scan
    fieldmap_rads_brainX.nii.gz # unwrapped phase image, for use with unwarping
    antsreg/transforms/ # transformations from each fieldmap to highres
  logs/ # directory for log files. Most python scripts write one here
  model/ # first-level GLM results
```