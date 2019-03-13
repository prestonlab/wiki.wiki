# Fundamentals

Data can be lost a few different ways:
* drive failure
* accidental deletion
* being misplaced

All of these can be avoiding with the right organization.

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
