# Univariate Analysis

FEAT can do basic preprocessing, as well as fit a general linear model (GLM) to the resulting data. Alternatively, you can do the basic preprocessing outside of feat (as in the [tutorial](https://github.com/prestonlab/fat/wiki/Tutorial)), and then use FEAT to run a GLM.

Below gives some basic notes on how to run a GLM using FEAT. The sample code snippets have not been tested extensively and may contain errors. See the [FEAT guide](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT) for details on running FEAT.

## Level 1

Below is some general advice for modeling individual runs (in FSL parlance, models of individual timeseries are referred to as "level 1" models).

### Setting up the Model
* Generate onset files for each condition of interest, for each subject and run to be modeled. Generally, you'll want to use the three-column format described in the FEAT documentation.
* Use the Feat GUI (`Feat &` on the virtual login node, or on an idev session)) to create an FSF file for one subject, one run.
 * Add the onset files created previously in three-column format. Generally, you should add onsets to model anything going on in the task during that run, that might explain some of the observed fMRI data. Apply filtering, and generally include derivative regressors (this allows for small differences in timing, such as those due to slice timing). Do not make regressors orthogonal.
 * If you used the FAT pipeline for preprocessing, generally you should use unfiltered and unsmoothed functional data in the `BOLD/antsreg/data` directory.
 * A good choice for output directory is: `[STUDYDIR]/[SUBJID]/model/[model]/[RUNID]`.
 * Turn off most optional steps (including registration), but use filtering and smoothing.
 * Add the `confound.txt` file from the QA directory for that run.
 * Check the design matrix.
 * Save the design to an FSF file. This file will be used to generate FSF for each subject/run combination that you need to model.

### Running the Level 1 GLMs

Create a custom FSF file for each subject and run. For example, say my sample FSF is saved as `loc_roi_bender_02_loc_1.fsf`. The name of the model is loc_roi, the sample subject is bender_02, and the sample run is loc_1. I've previously defined environment variables with a colon-separated list of all my subjects in $SUBJIDS, and a list of all runs to model in $RUNS. Then, to generate all FSF files and save them in $STUDYDIR/batch/glm/loc_roi/fsf:

```bash
prep_level1.sh loc_roi_bender_02.fsf $STUDYDIR/batch/glm/loc_roi/fsf loc_roi bender_02 loc_1 $SUBJIDS $RUNS
```

Check to make sure that each custom file looks correct.

Finally, run Feat on each run. For example, using [rlaunch](https://github.com/prestonlab/fat/wiki/Running-Scripts#using-rlaunch) to run estimation on all runs in parallel:

```bash
rlaunch "run_level1.sh loc_roi {s} {r}" $SUBJIDS $RUNS [launch options...]
```

The best launch options will depend a lot on how many runs you're processing, how big each run is, etc. For longer runs, Lonestar may not have enough memory on each node to process more than one at a time.

### Level 1 transformation

Higher-level FEAT analysis expects there to be registration information in the level 1 directory. But if you don't run registration through FEAT, by default there will be no information about how to put the data in standard space. Registration information is necessary even if you're running a level 2 model in native space.

To keep in native space (if only interested in individual-subject effects), run e.g.:
```bash
slaunch "identity_level1.py {s} $STUDYDIR/{s}/model/loc_roi/{r}.feat" $SUBJIDS $RUNS [launch options]
```

To transform to MNI space (must have created a template and run reg_anat2mni.py previously), e.g.: 
```bash
slaunch "transform_level1.py {s} $STUDYDIR/{s}/model/loc_roi/{r}.feat [path/to/template] -i Linear -a [reference anatomical number]" $SUBJNOS $RUNS [launch options]
```
  * If you have only one anatomical image per subject, the -a flag is not required.
  * You can use any type of interpolation supported by ANTS, but generally Linear interpolation seems to work well for this.

## Level 2

Level 2 analysis generally just involves taking contrasts that were estimated for each run, and averaging across runs. If different runs correspond to different conditions, you can also estimate within-subject contrasts here.

* Use Feat to create an FSF file for one subject.
 * Select each of the run `.feat` directories.
 * A good choice of output directory is: `[STUDYDIR]/[SUBJID]/model/[model]/level2`.
 * Use Fixed effects.
 * Set the weights for EV1 to have a 1 for each input. This will just average over the inputs, separately for each contrast set up in level 1.
 * Save the design to an FSF file.
* Prepare the reg directory of each `.feat` directory going into the level 2 analysis. See above for details.
* Prep an FSF file for each subject. Assuming that the sample FSF file is saved as `loc_roi_bender_02.fsf`, the model is named loc_roi, the sample subject is bender_02, and $SUBJIDS is a colon-separated list of subject IDs:
```bash
prep_level2.sh loc_roi_bender_02.fsf $STUDYDIR/batch/glm/loc_roi/fsf loc_roi bender_02 $SUBJIDS
```

Run the GLM on all subjects:
```bash
slaunch "run_level2.sh loc_roi {}" $SUBJIDS [launch options]
```

## Level 3

Level 3 analysis is used to test for group-level effects across subjects.

* Use Feat to create an FSF file for one contrast.
 * Select the `level2.gfeat/cope1.feat` directory for each subject.
 * A good choice of output directory is: `[STUDYDIR]/batch/glm/[model]/level3/cope1`.
 * Set one EV with a weight of 1 for all inputs. Set two contrasts: EV
   1 and EV -1. This should allow looking at positive and negative effects
* Prepare FSF files for each contrast (COPE). For example, if the sample file is is loc_roi_cope1.fsf, the sample cope is 1, and there are eight contrasts:
```bash
prep_level3.sh loc_roi_cope1.fsf loc_roi 8
```

To run the level 3 analysis on all contrasts:
```bash
slaunch "run_level3.sh loc_roi {}" $(seq -s : 1 8) [launch options]
```
