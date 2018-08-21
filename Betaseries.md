# Estimating a betaseries image

First, read this paper, which describes the technique we use to estimate activation to individual trials/stimuli:

Mumford, J. A., Turner, B. O., Ashby, F. G., & Poldrack, R. A. (2012). Deconvolving BOLD activation in event-related designs for multivoxel pattern classification analyses, 59(3), 2636–2643. http://doi.org/10.1016/j.neuroimage.2011.08.076

The lab has generally used the LS-S approach. We have a script, betaseries.py, based on code that Jeanette Mumford wrote, which implements that technique.

## Modeling one run

The first step is to set up FEAT to model one run. The important things to set are the regressors, including confound regressors, and highpass temporal filtering. For your functional data, use smooth_susan to do any smoothing of the functional data and apply the same temporal filtering specified in the model; then indicate that smoothed and filtered image as your input data.

To set up the design matrix correctly, you'll have to manually set up a regressor for each individual item; depending on how many items you need to model for each run, this may take a while. Add an EV (explanatory variable) for each item that you're modeling. Use the custom timing file option, and select a file with the onset times of each individual item (if each item is presented multiple times, this will have a row for each presentation).

Generally you'll want to add custom confound regressors, selecting the confound.txt file in the QA directory for the run being modeled. Save out the model using FEAT; this should generate an .fsf file and a bunch of other files. Finally, try running betaseries.py on that model. This should output a file for each EV in your model: ev000.nii.gz, ev001.nii.gz, etc.

## Modeling many runs

If processing one run seemed to give sensible results, then you can try running betaseries estimation for a whole subject. You first need a custom fsf file for each run. If you have an FSF file for one subject, one run, then you can use sed (a bash tool for string manipulation) to automatically make a version of the fsf file for each subject x run combination. prep_level1.sh is designed to create a full set of FSF files, given one example file. When you have all the custom FSF files, try running estimate_betaseries.py to run a whole subject.

estimate_betaseries.py assumes you’ve set up a FEAT model (saved in one .fsf file per run) that has a custom onset file for each stimulus that you want to model. The fsf files are assumed to be in `$STUDYDIR/batch/glm/$model/fsf/${model}_${subject}_${run}.fsf`, where `$model` is the whatever name you give the model, `$subject` is an ID, and `$run` is a run ID. It sets up the model and then runs betaseries.py, which is a script that Jeanette Mumford wrote, Meg Schlichting modified, and Neal Morton modified some more to make it more general purpose. betaseries.py just processes one run; estimate_betaseries.py processes a whole subject, and writes a single image with the beta estimate for each item, for each run.