# Overview

The lab uses multiple resources through [TACC](https://portal.tacc.utexas.edu/):

* [Corral](https://portal.tacc.utexas.edu/user-guides/corral) - data storage; be especially careful with these files, which include raw data from imaging experiments. Also known as the Stockyard file system. This same file system is available from each of TACC's clusters.
* [Lonestar 6](https://portal.tacc.utexas.edu/user-guides/lonestar6) - computing cluster used for data analysis
* [Stampede 2](https://portal.tacc.utexas.edu/user-guides/stampede2) - another computing cluster, mostly used by the lab when Lonestar 6 is under maintenance
* [Ranch](https://portal.tacc.utexas.edu/user-guides/ranch) - data archiving. See [data backup](https://github.com/prestonlab/wiki/wiki/Data-Backup) for details.

Take a look at the user manual for whatever resources you will be using before you start (see above for links). For the computing clusters, there will be a lot of information you likely won't need, for example on compiling MPI jobs, but it's useful at take a quick look to know what's there. If you will be running analyses, make sure to read the [Citizenship](https://portal.tacc.utexas.edu/user-guides/lonestar6#citizenship) section and the sections on managing data and submitting jobs.

This page gives a brief overview of the resources we have access to. See the [TACC](https://github.com/prestonlab/wiki/wiki/TACC) and [data backup](https://github.com/prestonlab/wiki/wiki/Data-Backup) pages for more details.

## Data storage

Every account comes with 1T storage on Stockyard, which is accessed in the $WORK directory. Raw data should be stored on Corral in the raw directory, using this [script](https://github.com/prestonlab/fat/blob/master/utils/backup_raw.sh). On each cluster, the lab's directory on Corral is at `/corral-repl/utexas/prestonlab`. Be especially careful with data in this directory. 

Temporary files generated from data analysis may be stored in $SCRATCH if they aren't needed for long (files in this filesystem are deleted periodically to save space) or $WORK. If you have used up all of your space on $WORK and cannot use $SCRATCH, you may use Corral to store files generated from analyses, but try to limit using Corral for this purpose as much as possible. We have a lot of space on Corral, but with multiple people analyzing large neuroimaging studies this space can become filled quickly. The lab pays an annual fee for this space.

We also have special directories on Lonestar 6 and Stampede 2 for storage during active analysis of a project. These directories are on the SCRATCH filesystem for each cluster, but are in a special location that TACC has agreed to not purge. Each directory is located in `/scratch/projects/ANTS` and each can hold up to 10T. So that we don't go over this quota, check how full the directory is before moving anything there. Run `du -h --max-depth 1 /scratch/projects/ANTS` to check how much storage is currently being used.

When in doubt about the best place to store data, check in with the group on Slack using the TACC channel.

## Running jobs

The lab has an allocation on TACC called ANTS, which applies to most TACC services, and a separate allocation, OTH21052, for Lonestar 6. These allocations come with access to service units (SUs). SUs are granted based on need for compute time. The lab's TACC Delegate (currently Neal Morton) can request additional SUs by submitting a ticket with a justification of what we'll do with those SUs. The Delegate periodically submits requests as needed to meet need.

Information about SUs is displayed upon logging into a cluster. Before submitting a job, calculate the number of SUs it would require at maximum. This is the number of hours times the number of nodes requested. If a user submits a job that could take up all of the remaining SUs, this will block job submission for everyone else. Never submit a job with more SUs than are currently left on the allocation. If you are planning analyses that will use more than 20% of the remaining SUs, contact the Delegate to make sure we will have enough SUs (more can always be requested, and will likely be granted if we have justification) and to check whether the your jobs can be made more efficient.
