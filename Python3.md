# Python 3 on TACC

There are modules available on TACC to set up python 2 and python 3 environments with a number of important packages for neuroimaging.

Many packages are dropping support for python 2 in 2020, and going forward will only support python 3. These [slides](https://www.dropbox.com/s/6avo1pm6o71289h/python3.pdf?dl=0) give an overview of the changeover from python 2 to 3.

## Initializing environments

Python 2:
```bash
module use /work/IRC/ls5/opt/modules
module use /work/IRC/ls5/opt/local/modules
module load python2
module load ircpy # IRC-installed packages
module load neuropy # user-installed packages
```

Python 3:
```bash
module use /work/IRC/ls5/opt/modules
module use /work/IRC/ls5/opt/local/modules
module load python3
module load neuropy3
```

## Included packages

In the python 3 version of neuropy, have:
* pandas - organizing and sorting data in table format
* nibabel - reading and writing neuroimaging files like `.nii.gz`
* mvpa2 - AKA pymvpa; multivariate analysis (may have problems on python 3)
* nilearn - multivariate pattern analysis
* brainiak - advanced imaging analysis
* mindstorm - partial representational similarity analysis
