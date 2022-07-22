## BIDS format

The BIDS format allows data from different studies to be represented in a predictable way.
It defines standards for organizing datasets from different sorts of experiments, including behavioral and fMRI studies.
See the [specification](https://bids-specification.readthedocs.io/en/stable/) for details.

## Extension to BIDS format for memory studies

To help organize information from different studies in the lab in a predictable and machine-readable way, we can extend the BIDS format to add information that is specific to memory studies.

An example for an associative inference task with AB, BC, and XY pairs:

```
├── ABstudy_events.json
├── ABtest_events.json
├── ACtest_events.json
├── BCXYstudy_events.json
├── BCXYtest_events.json
├── stimgroups.json
├── stimuli.json
├── stimuli.tsv
└── sub-01
    ├── beh
    │   ├── sub-01_ABstudy_events.tsv
    │   ├── sub-01_ABtest_events.tsv
    │   └── sub-01_BCXYtest_events.tsv
    ├── func
    │   ├── sub-01_ACtest_events.tsv
    │   └── sub-01_BCXYstudy_events.tsv
    └── sub-01_stimgroups.tsv
```
