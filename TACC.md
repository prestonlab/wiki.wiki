<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Introduction](#introduction)
- [Setting up your account on a TACC cluster](#setting-up-your-account-on-a-tacc-cluster)
  - [Setting up a basic environment](#setting-up-a-basic-environment)
    - [Python environment](#python-environment)
    - [Default file permissions](#default-file-permissions)
    - [Using a remote desktop](#using-a-remote-desktop)
    - [Running fsleyes](#running-fsleyes)
  - [Other set up tips](#other-set-up-tips)
    - [Setting up passwordless GitHub access](#setting-up-passwordless-github-access)
    - [Seting up symlinks and ssh config](#seting-up-symlinks-and-ssh-config)
- [Working on TACC](#working-on-tacc)
  - [Running jobs](#running-jobs)
  - [Copying data to and from work/scratch](#copying-data-to-and-from-workscratch)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Overview

Before starting work on TACC, read through the [Lab TACC Policies](https://github.com/prestonlab/wiki/wiki/Lab-TACC-Policies). See below for tips on setting up your account on a TACC cluster.

Of the various TACC clusters, Lonestar is generally the best fit for work in the lab. It's dedicated for Texas researchers and generally has shorter wait times than Stampede. We sometimes use Stampede as a backup cluster when Lonestar is under maintenance; maintenance periods happen once or twice a year and may last up to about a week.

The clusters all share the Stockyard filesystem, which is also referred to as WORK. Every user has a separate home directory on each cluster. There is also a separate scratch filesystem on each cluster. Software installed on WORK is available on each cluster, though note that the underlying libraries (e.g., the available Python versions) may differ between clusters; in some cases, this could change the behavior of software somewhat on different systems. The FreeSurfer maintainers recommend analyzing a group of participants in the same software environment to maintain consistency among them.

The clusters use the [Lmod system](https://www.tacc.utexas.edu/research-development/tacc-projects/lmod) to manage access to software. It allows many software packages to be loaded using simple `module` commands (see below for some examples).


# Setting up your account on a TACC cluster

Note: unlike Lonestar 5 and 6, the Stampede 2 and Frontera compute nodes cannot access Corral. To work with data stored on Corral using jobs on Stampede, you will have to make a copy on WORK or on SCRATCH. You can access Corral from the Stampede login nodes, just not from the compute nodes.

See [Lonestar 6 User Guide](https://portal.tacc.utexas.edu/user-guides/lonestar6), [Stampede 2 User Guide](https://portal.tacc.utexas.edu/user-guides/stampede2) or [Frontera User Guide](https://frontera-portal.tacc.utexas.edu/user-guide/) for general information.

> Note: On Frontera, there is a separate `small` queue for jobs using only 1 or 2 nodes. When running launch or ezlaunch, use the `-p small` flag to select the `small` queue. You must have ezlaunch 1.1.0 or greater installed to use this queue with launch.


## Setting up a basic environment

See [TACC's Bash Guide](https://docs.tacc.utexas.edu/tutorials/bashstartup/) for an overview of setting up a Bash environment.

The following commands can be either run at the terminal after you ssh into the cluster, or placed in your `$HOME/.bashrc` file (you can edit it using a program like nano) so the commands will run automatically every time you ssh into the cluster.

> Note: If you have made any changes to the `$HOME/.bashrc` file, and are running into problems that you need to diagnose, you can get a clean configuration by moving your existing file (e.g., `mv .bashrc dot_bashrc_backup`), logging out, and then logging back in.

* `module use /work2/03206/mortonne/software/modules` - make the lab's software modules accessible
* `module unload python2` - unload the old system python (not necessary for Lonestar 6, as Python 3 is loaded by default and there is no python2 module)
* `module load python3/3.9.7` - load a currently supported version of python (run `module spider python` to see all available versions of python)
* Optional: `unset PYTHONPATH` - this will avoid using any python packages installed at the system level, so only packages you install will be used
* `module load launcher/3.7` - load the launcher program that we use to submit jobs. This uses TACC's launch program with the Slurm job submission system to run commands in parallel across multiple nodes and cores.

You will likely need other modules loaded also, such as fsl, freesurfer, ants, or afni. Run e.g., `module spider fsl` to see all versions of fsl that can be loaded. It's a good idea to always specify the version to load explictly; for example, `module load fsl/6.0.4`. Like other commands, you can add any module load commands you need to your `.bashrc` file to run them every time you log in.


### Python environment

Python virtual environments are a good way to isolate different projects. You can create a virtual environment for each project, so it only has the packages you need. Each environment will be mostly isolated from changes to software installed on TACC, so this method is usually more reliable than trying to use globally installed python packages. It also helps avoid version conflicts between different python packages. You can even share environments with collaborators on a project so everyone is using the same python environment.
* `python3 -m venv myenv` - create a new virtual environment in the myenv directory
  * this command creates a directory containing a python environment. You can place it anywhere you want; usually WORK is a good place, as you can then access the same environment from Lonestar, Stampede, or Frontera. However, portability between clusters is inconsistent; Python virtual environments can be shared between Stampede and Frontera, but Lonestar 6 has a different Python set up and therefore requires a separate virtual environment
* `. myenv/bin/activate` - activate the environment so packages will be installed there
* `pip install -U pip` - upgrade pip
* `pip install ezlaunch` - installs the launch program and other utilities for launching jobs
* `pip install mindstorm` - installs some tools for RSA and plotting. Also installs `lsvol`, which shows a quick view of all `.nii.gz` files in a directory with their size and resolution
* Use pip to install any other python packages you need
* See [PyMVPA](https://github.com/prestonlab/wiki/wiki/Installing-PyMVPA) for instructions on installing PyMVPA

Once the environment is set up, when logging in again, you only have to run the activate command (e.g., `. myenv/bin/activate`) to set up your python environment again with all your installed packages. You can put the activate command in your `.bashrc` file to run it automatically when  you log in.


### Default file permissions

It's also a good idea to set your `umask`. The `umask` defines the default permissions that new files you create will have. One reasonable way to set this is so you and your group (i.e., other people in the lab) will have read/write/execute permissions, but others will not have access. Add this line to your `~/.bashrc` file to set up those permissions:

```bash
umask 007
```

The first number is the user (yourself), second is all users in your group (the lab), and third is others. Note that this is a "mask", so 0 means no restriction on permissions. 7 means complete restrictions, i.e., no read, write or execute permissions for those users. If you set `umask 002`, then people in the lab will be able to move or delete your files; collaborators not in the lab will be able to read them but not modify or delete them.


### Using a remote desktop

You can easily get a remote desktop running on a compute node, which can be helpful for running graphical applications like fsleyes. This is tested and works very well on Lonestar6, and may be supported on other clusters also (see their documentation for details). From a login node on LS6, run this command:

```bash
sbatch /share/doc/slurm/job.dcv
```

Wait for it to start, then check the output file. For example, `cat dcvserver.out`. It will show an IP address that you can visit in a web browser to connect to a remote desktop running on the compute node. You should see a prompt to enter your TACC username and password.


### Running fsleyes

A good way to run graphical applications like fsleyes is using a remote desktop (see above). You can also try to run them using X11, though this tends to be finicky. Currently, the only known way to run fsleyes on LS6 is using a remote desktop. On other systems, the instructions below should work.

You can run graphical applications through ssh sessions on TACC, but it requires some configuration. First, you must install X11 on your computer (on macs, you can install XQuartz). XQuartz needs to be open before you start your ssh session. Then, when opening an ssh connection, you must enable X11 (this a graphics program that can be used to run graphical applications over a remote connection). You can add these lines to your `~/.ssh/config` file to enable it for all connections:

```bash
Host *
     ForwardX11 yes
     ForwardX11Trusted yes
```

To run fsleyes, you must run (on your local machine)

```bash
defaults write org.xquartz.X11 enable_iglx -bool true
```

to enable OpenGL. Restart XQuartz to apply your changes. Finally, ssh onto TACC (tested on Frontera), open an idev session (just type `idev` to get 30 minutes on a development queue node), and run:

```bash
module load fsl/6.0.4
module load swr
swr fsleyes &
```

to launch fsleyes. You will see warnings, but it should open a window with fsleyes. If that doesn't work (a fsleyes window never opens), it seems to sometimes help if you use the Terminal in XQuartz (in the drop-down menus, Applications>Terminal) instead of the main macOS Terminal program.

> As of 2021-12-14, this doesn't seem to work on Lonestar6. There is no swr module available, despite SWR being mentioned in the LS6 user guide. Attempting to run fsleyes directly throws a `GLXBadCurrentWindow` error.

## Other set up tips

### Setting up passwordless GitHub access

On the cluster, run this to get the ssh key for your account:
```bash
cat ~/.ssh/authorized_keys
```

On GitHub, go to your account settings, then "SSH and GPG keys". Click "New SSH key", then copy and paste your ssh key from the cluster. Now you should be able to clone projects from GitHub without having to enter a username and password. For example:

```bash
git clone git@github.com:prestonlab/tesser.git
```


### Seting up symlinks and ssh config

There are a lot of filesystems available on TACC, so it can help to have links to simplify accessing them. You can create links using the `ln -s` command. For example:

```bash
ln -s $STOCKYARD2 ~/work  # a link to your main work directory in ~/work
ln -s /corral-repl/utexas/prestonlab/ ~/data
ln -s $SCRATCH ~/scratch
```

On your local machine, you can also save connection settings to make ssh and file transfers easier. Edit your `~/.ssh/config` file to add something like:

```bash
Host lonestar6
     Hostname ls6.tacc.utexas.edu
     User mortonne
```

Now you can transfer files with much shorter commands. For example, to copy a directory from your local machine to Corral:

```bash
scp -r mydir lonestar6:data
```

instead of

```bash
scp -r mydir mortonne@ls6.tacc.utexas.edu:/corral/utexas/prestonlab
```


# Working on TACC 

## Running jobs

There are a few ways to do things on TACC:
* Run on a login node. This involves using ssh to access the cluster, and then running commands 
  there. There aren't many login nodes, and they're a shared resource, so don't run any demanding 
  programs on the login nodes. Things like moving or copying files (e.g., using the `mv` or `cp` 
  commands) or running small python programs that don't require much memory or CPU power is fine 
  to do on the login nodes.
* Run commands using an interactive session. This can be as simple as just entering the command
  `idev`, which is short for interactive development. After a delay, you will have access to a 
  compute node, which will have multiple cores and a lot of RAM (the exact hardware varies by cluster). 
  By default, this will give you 30 minutes on the development queue (run `idev -h` for options), which
  can usually be accessed relatively quickly. Using `idev` lets you test out commands on a compute node 
  interactively, without having to figure out the commands you want to run ahead of time.
* Submit a job to run multiple commands. This allows you to take advantage of multiple nodes and/or
  the multiple cores on each node.

To do most things on TACC, you'll want to submit a job to run a command on a compute node. Here
are some test jobs to get you started. This assumes that you have the launcher module loaded,
and have installed the ezlaunch python package.

* `launch 'echo "hello world"' -N 1 -n 1 -p development -r 00:05:00`
  * runs one command that prints "hello world" to output
  * will create a file starting with "launch.o" in your current directory with the output from the job
* `export BATCHDIR="mybatchdir"; slaunch 'echo "{}"' 1:2:3 -N 1 -n 3 -p development -r 00:05:00`
  * runs three commands in parallel on one node
  * the BATCHDIR variable determines where job output will be saved


## Copying data to and from work/scratch

On some clusters, compute nodes cannot access Corral, so to work with data from Corral you will have to first copy your data to work or scratch. If working on scratch, you will then have to copy your results to Corral or work to save them for long term. The rsync program can make this easier by allowing you to copy just the files you need. Here's an example script:

```bash
#!/bin/bash
#
# Pull Tesser RSA results for local analysis.

if [[ $# -lt 2 ]]; then
    echo "Usage: pull_tesser_rsa.sh src dest [rsync flags]"
    exit 1
fi

src=$1
dest=$2
shift 2

rsync -azvu "$src" "$dest" \
    --include="batch/" \
    --include="batch/rsa/" \
    --include="batch/rsa/*/" \
    --include="batch/rsa/*/*/" \
    --include="*.npz" \
    --include="*.csv" \
    --exclude="*" "$@"
```

The `--include` flags explicitly specify which paths (relative to the main source and destination directories) should be included, and which file patterns should be included. To include a nested directory, you also have to include each of its parent directories. The `*` is a wildcard character that matches any string; for example, `batch/rsa/*/` will match any directory under `batch/rsa`, and `*.csv` will match any CSV file. At the end, the `--exclude="*"` flag excludes any files that haven't previously been explicitly included. The `\` characters make it so the code can be split over multiple lines (technically, the backslash "escapes" the following newline character so that Bash doesn't interpret it).

For example, if this script were on your path you could run `pull_tesser_rsa.sh $WORK/tesser/ $SCRATCH/tesser --dry-run` to see what files would be sent, and then remove the `--dry-run` flag to actually send the files. The `-azvu` flags indicate that you will only send files if they from the source to the destination if they don't exist at the destination, or if the source files have been modified more recently.

See also [backing up data](https://github.com/prestonlab/wiki/wiki/Data-Backup).
