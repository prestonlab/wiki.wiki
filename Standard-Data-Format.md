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

### Stimulus groups

If every participant is assigned the same grouping of stimuli, then the stimulus groups can be defined at the root directory in a single `stimgroups.tsv` file. If the stimulus groups vary by participant, then each participant can have a separate file (e.g., `sub-01/sub-01_stimgroups.tsv`).

| Column name | Requirement level | Data type | Description |
| ----------- | ----------------- | --------- | ----------- |
| group_id    | REQUIRED          | string    | Identifier for the group (e.g., a pair or triad of items). |
| group_type  | OPTIONAL          | string    | The type of grouping (e.g., an ABC triad or XY pair). |

Additional columns may be added to describe other properties of the stimulus groups. These columns SHOULD be described in an accompanying JSON sidecar file.

Example of a `stimgroups.tsv` file:

| group_id   | group_type | A         | B          | C          | X          | Y          |
| ---------- | ---------- | --------- | ---------- | ---------- | ---------- | ---------- |
| 01         | ABC        | place_011 | object_034 | object_092 | n/a        | n/a        |
| 02         | ABC        | face_032  | object_014 | object_002 | n/a        | n/a        |
| 03         | XY         | n/a       | n/a        | n/a        | object_142 | object_067 |

An alternate "long" format:

| group_id   | group_type | stim_type | stim_id    |
| ---------- | ---------- | --------- | ---------- |
| 01         | ABC        | A         | place_011  |
| 01         | ABC        | B         | object_034 |
| 01         | ABC        | C         | object_092 |
| 02         | ABC        | A         | face_032   |
| 02         | ABC        | B         | object_014 |
| 02         | ABC        | C         | object_002 |
| 03         | XY         | X         | object_142 |
| 03         | XY         | Y         | object_067 |

Example of a sidecar `stimgroups.json` file describing the columns:

```
{
    "group_id": {
        "LongName": "Group identifier",
        "Description": "ID of each triad or pair stimulus grouping."
    },
    "group_type": {
        "LongName": "Group type",
        "Description": "Type of stimulus grouping",
        "Levels": {
            "ABC": "Triad presented as AB and BC pairs",
            "XY": "Pair presented along with BC pair learning"
        }
    },
    "A": {
        "LongName": "A item identifier"
        "Description": "Stimulus ID for the A item in this group"
    },
    ...
}
```
