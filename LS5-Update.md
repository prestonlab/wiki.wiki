# modules with known problems

* swr
* freesurfer
* hdf5

# Other problems

## fmriqa.py

First, update your copy of the fmriqa project:
```bash
cd ~/analysis/fmriqa # or wherever your copy is
git pull
```

Put the following lines in your .bashrc:

```bash
module use /work/IRC/ls5/opt/local/modules
module load neuropy
```

## FreeSurfer

Chad is attempting to recompile, starting with 5.3.0.

## python2

What was the `python` module is now called `python2`. You'll probably need to change that in your .bashrc.

## module loading problems

Problem: When running jobs, get errors that say the module command does not exist.

Solution: At the top of the block that loads modules, change the if statement to:

```bash
if [ -z "$__BASHRC_SOURCED__" ] && $(shopt -q login_shell); then
  export __BASHRC_SOURCED__=1
```
This will prevent the module commands from running when you submit a job.

## MPI errors

Problem: various errors involving MPI, when running python scripts?

Partial solution: unload the hdf5 module. Comment it out in your .bashrc so it won't load by default. This means that we can't save pymvpa datasets to disk, but that isn't used much in lab scripts.

# Changes

You can now easily install python packages to your home directory. Any package that's on the Python Package Index (PyPI) should be installable using pip.

```bash
pip install --user [package name]
```