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

The `_events.tsv` and `_events.json` files are defined by the BIDS specification. Here, we define files to provide information about stimuli and groups of stimuli learned by participants in the study (e.g., ABC triads and XY pairs).

### Stimuli

The BIDS specification includes an optional `stim_file` column that may be included in task events files. However, in memory experiments, often more than one stimulus is presented at a time, and tasks often involve associating groups of stimuli. To help organize stimulus information, this extension to BIDS includes additional `stimuli.tsv` and `stimgroups.tsv` files.

Stimuli that appear in stimulus groups (e.g., pairs or triads) presented in the study SHOULD be documented in a `stimulus.tsv` file. Other stimuli that were not included in a stimulus group (documented in a `stimgroups.tsv` file; see below) MAY be included in the file also. For example, stimuli presented during a category localizer task don't need to be in the `stimulus.tsv` file.

| Column name | Requirement level | Data type | Description |
| ----------- | ----------------- | --------- | ----------- |
| stim_id     | REQUIRED          | string    | Identifier for the stimulus (must be unique among stimuli used in the study). |
| stim_file   | OPTIONAL          | string    | Represents the location of the stimulus file (such as an image, video, or audio file) presented at the given onset time. There are no restrictions on the file formats of the stimuli files, but they should be stored in the /stimuli folder (under the root folder of the dataset; with optional subfolders). The values under the stim_file column correspond to a path relative to /stimuli. For example images/cat03.jpg will be translated to /stimuli/images/cat03.jpg. |

Other columns can be added to indicate information about each stimulus, such as its category. Additional columns SHOULD be documented in an accompanying JSON sidecar file.

An example `stimuli.tsv` file:

| stim_id        | stim_file                 | category | subcategory |
| -------------- | ------------------------- | -------- | ----------- |
| Angelina Jolie | female/Angelina_Jolie.jpg | person   | female      |
| Barack Obama   | male/Barack_Obama.jpg     | person   | male        |
| Yosemite       | natural/Yosemite.jpg      | place    | natural     |
| Eiffel Tower   | manmade/Eiffel_Tower.jpg  | place    | manmade     |

A corresponding `stimuli.json` sidecar file:

```
{
    "category": {
        "LongName": "Stimulus category",
        "Description": "Stimulus category",
        "Levels": {
            "person": "Famous person",
            "place": "Famous place"
        }
    },
    "subcategory": {
        "LongName": "Stimulus subcategory",
        "Description": "Stimulus subcategory",
        "Levels": {
            "female": "Female famous person",
            "male": "Male famous person",
            "manmade": "Landmark created by humans",
            "natural": "Natural landmark"
        }
    }
}
```

### Stimulus groups

If every participant is assigned the same grouping of stimuli, then the stimulus groups can be defined at the root directory in a single `stimgroups.tsv` file. If the stimulus groups vary by participant, then each participant can have a separate file (e.g., `sub-01/sub-01_stimgroups.tsv`).

| Column name | Requirement level | Data type | Description |
| ----------- | ----------------- | --------- | ----------- |
| group_id    | REQUIRED          | string    | Identifier for the group (e.g., a pair or triad of items). |
| group_type  | REQUIRED          | string    | Item types within the group (e.g., an A-B-C triad or an X-Y pair). The group type MUST correspond to columns, separated by dashes (-), that indicate the `stim_id` of each stimulus in the group. For example, if a `group_type` is `A-B-C`, then there MUST be `A`, `B`, and `C` columns indicating the identifier of each of those stimuli in the group. |

Additional columns may be added to describe other properties of the stimulus groups. These columns SHOULD be described in an accompanying JSON sidecar file.

Example of a `stimgroups.tsv` file:

| group_id   | group_type | A              | B         | C          | X          | Y          |
| ---------- | ---------- | -------------- | --------- | ---------- | ---------- | ---------- |
| 01         | A-B-C      | Eiffel Tower   | mug       | chair      | n/a        | n/a        |
| 02         | A-B-C      | Angelina Jolie | paperclip | basketball | n/a        | n/a        |
| 03         | X-Y        | n/a            | n/a       | n/a        | pail       | ladder     |

Example of a sidecar `stimgroups.json` file describing the columns:

```
{
    "group_id": {
        "LongName": "Group identifier",
        "Description": "ID of each triad or pair stimulus grouping"
    },
    "group_type": {
        "LongName": "Group type",
        "Description": "Type of stimulus grouping",
        "Levels": {
            "A-B-C": "Triad presented as AB and BC pairs",
            "X-Y": "Pair presented along with BC pair learning"
        }
    },
    "A": {
        "LongName": "A item",
        "Description": "Person or place presented in an AB pair"
    },
    "B": {
        "LongName": "B item",
        "Description": "Object presented with AB and BC pairs"
    },
    "C": {
        "LongName": "C item",
        "Description": "Object presented in a BC pair"
    },
    "X": {
        "LongName": "X item",
        "Description": "Object presented with an XY pair"
    },
    "Y": {
        "LongName": "Y item",
        "Description": "Object presented with an XY pair"
    }
}
```

### Passing BIDS validation

The BIDS validator will raise an error if it finds the extra files specified in this extension. To indicate that BIDS validator should allow these files, add them to a `.bidsignore` file in the base of the BIDS directory with the following contents:

```
*stimuli.json
*stimuli.tsv
*stimgroups.json
*stimgroups.tsv
```
