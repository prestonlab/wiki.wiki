## Background

Analysis of fMRI data has recently been improved in a few ways:
* There is a standard data structure, BIDS, to organize whole fMRI studies, keep track of what scans have been run, the parameters of those scans, and any associated behavioral data.
* A framework, Nipype, has been developed to bring all fMRI analysis toolboxes together under one roof. Nipype also helps to manage running tools using multiple cores and making sure they have enough memory to run. Nipype is often used together with a Docker or Singularity container. Containers make it easier to use hard-to-install software; instead of installing all dependencies (FSL, FreeSurfer, AFNI, etc.) yourself, you just install one container.
* Using BIDS and Nipype, a community of fMRI researchers has put together "BIDS Apps" that work with any dataset in BIDS format. The most important one for our purposes is fMRIprep, which runs all the common preprocessing steps applied to fMRI data.

A presentation by Neal Morton ([slides](https://github.com/prestonlab/wiki/blob/master/fMRIprep.pdf), [recording](https://utexas.box.com/s/0xjhpumrygotnnyf3kqnrrfm0g3flx50)) gives an overview of preprocessing tools and how to use BIDS format and fMRIprep.

## Resources

General resources:
* [HeuDiConv](https://heudiconv.readthedocs.io/en/latest/index.html) - flexibly converts data from any study to BIDS format. Uses a Python script to handle the complicated parts, so it's very flexible, but also somewhat complicated and a little confusing to use.
* [BIDS](https://bids-specification.readthedocs.io/en/stable/) - defines how to organize data files and metadata for MRI images. Also defines a standard way to represent task events (e.g., stimulus presentations, responses, feedback). The standard is gradually growing through community-organized BEPs (BIDS extension proposals) that are bringing in more types of data (e.g., a standard for eyetracking data is under development).
* [BIDS-validator](https://neuroimaging-core-docs.readthedocs.io/en/latest/pages/bids-validator.html) - program that checks to make sure required files are present and are consistent with one another (e.g., if two participants have different scans, will get a warning).
* [PyBIDS](https://bids-standard.github.io/pybids/) - Python package for working with BIDS datasets. Can do things like get all the T1w scans in a dataset, or all files related to a specific task. Can be used to read metadata from JSON sidecar files.
* [fMRIprep](https://fmriprep.org/en/stable/) - big program that runs many steps of preprocessing, including slice-time correction, motion correction, unwarping, cortical reconstruction and segmentation using FreeSurfer, and sampling of functional data in anatomical template or surface space. Usually run using [Docker](https://docs.docker.com/) on desktop computers or using [Singularity/Apptainer](https://sylabs.io/guides/3.5/user-guide/introduction.html)
* [Nipype](https://nipype.readthedocs.io/en/latest/) - runs the steps of fMRIprep under the hood. It's not necessary to interact with Nipype directly when running fMRIprep.
* [Singularity](https://containers-at-tacc.readthedocs.io/en/latest/singularity/01.singularity_basics.html) - helpful for running complex software like fMRIprep. Instead of installing the programs it needs manually, download a "container" that includes all dependencies. Singularity can be used on TACC to run these containers, and containers are available for many programs like fMRIprep, MRIqc, and BIDS-Validator. Images for some programs are available at `/work/03206/mortonne/software/images`.

Examples:
* [Sardonyx](https://github.com/prestonlab/sardonyx) - an example of converting two studies to BIDS and running fMRIPrep.
* [Tesser](https://github.com/prestonlab/tesser) - an example of a full analysis using BIDS fMRIprep. Includes examples of converting scan DICOMs to BIDS format using HeuDiConv and converting behavioral data to BIDS-formatted events files. Also includes examples of using fMRIprep output to run searchlight analyses.
* [Bender](https://github.com/prestonlab/bender) - another example of BIDS conversion using HeuDiConv.

## Recommended workflow

_This section is under construction._

This [walkthrough](https://utexas.zoom.us/rec/share/sUdjxkh6lH6fMeTc4JAvWxn7FUQyiGdM9f1OIDcVI718rGDwdV4htqCGZJlpQtAv.0GT8hCNYTzLOLIr3) by Neal Morton shows an example of setting up conversion for a new study. Also see the (Stanford HeuDiConv Walkthrough)[https://reproducibility.stanford.edu/bids-tutorial-series-part-2a/], which runs things a little differently, but goes over the same basic steps.

### Overview

Code is often much easier to develop and test locally, where you can install and run any software you want. This workflow sets things up so that you develop code locally and then run it on a TACC resource like Lonestar 6. By working locally, you can use an integrated development environment (IDE) to help you develop your code. It can make a lot of things easier with features like checking your code syntax and looking up documentation for you. Part of the workflow is setting up a Python package that can quickly be installed anywhere you want. All the code will be tracked on GitHub, so you'll always be able to look up what changes have been made and when; this can be really useful during analysis of an fMRI dataset, which can take a long time. This also makes code easy to share, so that you can invite other people to contribute code or give feedback.

### Initial setup

See [Code project management](https://github.com/prestonlab/wiki/wiki/Code-project-management) for details on setting up an analysis project. The explanation below gives the highlights that are most important for data conversion.

* First, create a new repository on GitHub. This can be either under your personal account or under the lab's prestonlab organization. Choose to add a README file; this is a good place to put basic documentation for your project.
* Download an IDE (integrated development environment) like PyCharm or Visual Studio to whatever local computer you're working on. These programs usually have free licenses for people who sign up with a .edu email address.
* Get a clone of the repository you made on GitHub (you can do this through PyCharm if you link your GitHub account, and Visual Studio may have a similar tool).
* Set up a Python environment. [Miniconda](https://docs.conda.io/en/latest/miniconda.html) is a good way to do this. Can set up a conda environment, activate it, and then run e.g. `conda install python=3.9` to get an installation of Python 3.9. Then you'll install any dependencies (e.g., numpy, scipy) in that environment.
* Set up any dependencies by defining them in a `pyproject.toml` file at the base of your repository. See [Sardonyx](https://github.com/prestonlab/sardonyx) for an example of this. You can copy the `pyproject.toml` file from that to get started. See [Setuptools](https://setuptools.pypa.io/en/latest/userguide/index.html) for details. To get started, we can just add `heudiconv` as a dependency.
* Install your project by running `pip install -e .`. This will install any dependencies you listed in the `pyproject.toml` file. You'll re-run this any time you add new package files or scripts.

### Running HeuDiConv locally

* Make sure HeuDiConv is installed into your Python environment. You can do this by adding it to your `pyproject.toml` file in the dependencies list, and then running `pip install -e .` within your project directory.
* Get a copy of the DICOM files for one example participant on your local computer.
* Run HeuDiConv without any heuristic file, using something like this: `heudiconv -o heudiconv_test -f convertall -s 01 -c none --overwrite`. This should generate a TSV file with information about the scans, in a subdirectory of the `.heudiconv` directory. Get a copy of that using something like: `cp heudiconv_test/.heudiconv/01/info/dicominfo.tsv heudiconv_test/`. Open that TSV file using a program like Excel. This will show you all the scan properties that HeuDiConv has scraped from the DICOM files, which can be used to organize them.

Next, your goal is to set up a heuristic file that is customized for your study. A heuristic file is a Python script that takes scan properties and uses them to organize output NIfTI files however you specify. There are a few examples from the lab you can look at the get started:
* (Sardonyx)[https://github.com/prestonlab/sardonyx/blob/main/bin/sardonyx_heuristic.py]
* (Quality assurance test scans)[https://github.com/prestonlab/slice/blob/master/bin/slice_heuristic.py]

To test out a given heuristic, run something like: `heudiconv -o heudiconv_test2 -f [path_to_heuristic] -s 01 -c none --overwrite`. HeuDiConv seems to cache some information from previous runs, so if the heuristic has changed, you'll need to either delete the `.heudiconv` subdirectory or write to a new directory to make sure the changes take effect. In the `.heudiconv` subdirectory, you should see a file with `auto` in the name. That file shows how the NIfTI files will be arranged into subdirectories, and how they will be named, when you actually run the conversion. Edit the heuristic file and rerun HeuDiConv until you get the right format. See the [BIDS specification](https://bids-specification.readthedocs.io/en/stable/) for details.

Once the mapping looks right, actually run the conversion by changing `-c none` to `-c dcm2niix`. Use the [BIDS Validator](https://bids-standard.github.io/bids-validator/) to make sure the format is correct and to help spot any problems. There are multiple ways to run the validator, using a web browser, Python, or a Docker container (this is the easiest method on TACC).
