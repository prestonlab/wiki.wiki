# Introduction

We want to have a basic standard for experiment code, data, and documentation to make them easier to find and archive. The BIDS standard gives a good way to organize raw data for a given version of an experiment, but I don't know of a standard for organizing different versions of an experiment together with code, stimuli, etc.

# Draft standard

Example directory structure for a study:

```bash
study_name/
    README.txt
    code/
        v1.0/
        v2.0/
    doc/
        v1.0/
        v2.0/
    data/
        v1.0/
            sub-101/
            sub-102/
        v2.0/
            sub-201/
            sub-202/
    pub/
        posters/
        manuscripts/
```

Guidelines:
* The `study_name` shouldn't have any spaces or dashes in it. Underscores are allowed.
* Data should be stored under a version tag (e.g., v1.0). This makes it clear what versions of the code were used to collect which data. The specific version tags used are flexible, but a sensible organization would be to use v0.1, v0.2, etc. for piloting, then start with v1.0 for the first version used for actual data collection.
* Subject IDs can be whatever makes sense for the study, but generally should be zero-padded numbers (e.g., "002" instead of "2") so that there is a consistent number of digits (this also makes sure that sorting is consistent). Subject directories should be named `sub-[subject ID]` (e.g., `sub-002`) to match the BIDS standard. A given subject code should be unique across all versions of the study. For example, if v1.0 has subjects 101-120, then you could start v2.0 with subject 201.
* The data directory for each experiment version should have a `participants.tsv` with demographic information about each participant. See the [BIDS format](https://bids-specification.readthedocs.io/en/stable/) for details.
* If you are running a behavioral pilot followed by a scanning study, the scanning study code and data should have its own version code, e.g. v1.0 for the behavioral pilot, and v2.0 for the scanning study. If you make any substantive change to the experiment, increment the version code and document what you changed in the README.txt file. Relatively minor changes can be indicated by the minor version number, e.g. changing from v1.0 to v1.1.
* The full source code needed to run each version of the experiment should be in the code directory. This should also contain any necessary stimulus files. The README.txt should contain installation instructions and information about dependencies (e.g., "tested on MATLAB R2019a using PsychToolbox 3.0.15" or "requires python packages scipy, numpy, and pandas").
* The `README.txt` file should also contain a section for each version of the code, indicating what has changed since the previous version, and what data were collected using that version of the study.
* Include a list of all people who contributed to design, development, data collection, etc. in the `README.txt` file under a "Contributors" section, with a list of how each person contributed. Keep it up to date as the project continues.
* The `doc` subdirectory should contain, at a minimum, a document with instructions for the participant and a document with instructions for the experimenter.
* The `data` directory for each version should be organized according to [BIDS format](https://bids-specification.readthedocs.io/en/stable/).
* The whole directory structure for the study should be on the server and on Corral.
* The `pub` directory is optional, and just gives a standard place to store posters and manuscripts reporting on the study if available.

Questions:
* What is the best way to organize the directory?
  * Type of information first (code, data, and doc at the top level) - this makes different aspects of the study easier to share, as you may want to, for example, share just the code or just the documentation.
  * Version tag first (v1.0, v2.0, etc. at the top level) - this makes it easier to move around whole versions of the experiment, including data, code, and documentation, together.
* How strongly should we require BIDS compliance? If everything is required to be BIDS-compatible, then things will be easier to organize later.
* Where should the data be stored? Could make a "bids" directory on both the server and on Corral, and have only standardized data stored there.
* Does BIDS have a standard way to deal with multiple experiment versions?
