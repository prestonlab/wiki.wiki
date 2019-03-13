# Fundamentals

Data can be lost a few different ways:
* drive failure
* accidental deletion
* being misplaced

All of these can be avoided with the right organization. 

At a minimum, there should always be two copies of raw data from a study. The standard backup in the lab is to have a copy on Corral and a copy on Ranch. This applies to all data, including behavior-only studies or behavioral pilots for fMRI studies. A single location with standard organization is used to help avoid data becoming lost as people leave the lab.

# Standard Backup

All studies should be backed up to Corral. From there, the lab's data manager will make archives to place on Ranch. These subdirectories hold data for different types of studies. This could include different datasets under a given project. For example, behavioral piloting for a scan study should go in the behav directory, while the scanned data (including behavior) should go in the fmri directory.

```bash
/corral-repl/utexas/prestonlab/raw/behav
/corral-repl/utexas/prestonlab/raw/fmri
/corral-repl/utexas/prestonlab/raw/ecog
```

In the future, we will transition to using BIDS format to store raw experiment data and metadata in a standard, comprehensive format. For now, fmri archives just consist of the DICOM file directories obtained from the scanner. The most important thing is to make sure you have enough copies of the data to avoid data loss, regardless of the format.

# Backup Locations

## BIC

## Corral

Archive files created on Corral in /corral-repl/utexas/prestonlab/raw are part of the Preston Lab data repository and will be kept backed up on Ranch. Files on Corral are mirrored, so there is protection from drive failure, but there is no protection from accidental file deletion. If a file on Corral is deleted, it will immediately also be deleted in the mirrored copy of Corral. Therefore, it is important to keep another copy of data on Ranch.

An easy way to setup a data archive for a study is to make archive files of individual subject directories.

```bash
tar -czf archive_file.tar.gz dir_to_archive # make an archive from a directory
tar -tf archive_file.tar.gz # list all files in an archive
```

## Ranch

## Psychology Department Server
