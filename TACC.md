# Introduction

Before starting work on TACC, read through the [Lab TACC Policies](https://github.com/prestonlab/wiki/wiki/Lab-TACC-Policies). Also see [Getting started on TACC](https://github.com/prestonlab/wiki/wiki/TACC-startup) for some tips on getting up to speed once you have access.


# Basic set up on Stampede 2/Frontera

Note: unlike Lonestar 5, the Stampede 2 and Frontera compute nodes cannot access Corral. To work with data stored on Corral using jobs on Stampede, you will have to make a copy on WORK or on SCRATCH. You can access Corral from the Stampede login nodes, just not from the compute nodes.

See the [Stampede 2 User Guide](https://portal.tacc.utexas.edu/user-guides/stampede2) or the [Frontera User Guide](https://frontera-portal.tacc.utexas.edu/user-guide/) for general information.

> Note: On Frontera, there is a separate `small` queue for jobs using only 1 or 2 nodes. When running launch or ezlaunch, use the `-p small` flag to select the `small` queue.


## Setting up a basic environment

The following commands can be either run at the terminal after you ssh into Stampede, or placed in your `$HOME/.bashrc` file (you can edit it using a program like nano) so the commands will run automatically every time you ssh into Stampede.

> Note: If you have made any changes to the `$HOME/.bashrc` file, and are running into problems that you need to diagnose, you can get a clean configuration by moving your existing file (e.g., `mv .bashrc dot_bashrc_backup`), logging out, and then logging back in.

* `module use /work2/03206/mortonne/software/modules` - make the lab's software modules accessible
* `module unload python2` - unload the old system python (not necessary for Frontera, as Python 3.7 is loaded by default)
* `module load python3/3.7.0` - load a currently supported version of python (not currently needed for Frontera, but a good idea to run anyway in case the default version of python changes)
* Optional: `unset PYTHONPATH` - this will avoid using any python packages installed at the system level, so only packages you install will be used
* `module load launcher/3.7` - load the launcher program

You will likely need other modules loaded also, such as fsl, freesurfer, ants, or afni. Run e.g., `module spider fsl` to see all versions of fsl that can be loaded. It's a good idea to always specify the version to load explictly; for example, `module load fsl/6.0.4`. Like other commands, you can add any module load commands you need to your `.bashrc` file to run them every time you log in.


### Default file permissions

It's also a good idea to set your `umask`. The `umask` defines the default permissions that new files you create will have. One reasonable way to set this is so you and your group (i.e., other people in the lab) will have read/write/execute permissions, while others will have read-only access. Add this line to set up those permissions:

```bash
umask 002
```

The first number is the user (yourself), second is all users in your group (the lab), and third is others. Note that this is a "mask", so 0 means no restriction on permissions. 7 means complete restrictions, i.e., no read, write or execute permissions for those users. If you set `umask 002`, then people in the lab will be able to move or delete your files; collaborators not in the lab will be able to read them but not modify or delete them.


### Running fsleyes

You can run graphical applications on TACC, but it requires some configuration. First, you must install X11 on your computer (on macs, you can install XQuartz). XQuartz needs to be open before you start your ssh session. Then, when opening an ssh connection, you must enable X11 (this a graphics program that can be used to run graphical applications over a remote connection). You can add these lines to your `~/.ssh/config` file to enable it for all connections:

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


## Recommended: setting up a python environment

Python virtual environments are a good way to isolate different projects. You can create a virtual environment for each project, so it only has the packages you need. Each environment will be mostly isolated from changes to software installed on TACC, so this method is usually more reliable than trying to use globally installed python packages. It also helps avoid version conflicts between different python packages. You can even share environments with collaborators on a project so everyone is using the same python environment.
* `python3 -m venv myenv` - create a new virtual environment in the myenv directory
  * this command creates a directory containing a python environment. You can place it anywhere you want; usually WORK is a good place, as you can then access the same environment from Lonestar, Stampede, or Frontera
* `. myenv/bin/activate` - activate the environment so packages will be installed there
* `pip install -U pip` - upgrade pip
* `pip install ezlaunch` - installs the launch program and other utilities for launching jobs
* `pip install mindstorm` - installs some tools for RSA and plotting. Also installs `lsvol`, which shows a quick view of all `.nii.gz` files in a directory with their size and resolution
* Use pip to install any other python packages you need
* See [PyMVPA](https://github.com/prestonlab/wiki/wiki/Installing-PyMVPA) for instructions on installing PyMVPA

Once the environment is set up, when logging into Stampede again, you only have to run the activate command (e.g., `. myenv/bin/activate`) to set up your python environment again with all your installed packages. You can put the activate command in your `.bashrc` file to run it automatically when  you log in.


## Recommended: setting up passwordless GitHub access

On the cluster, run this to get the ssh key for your account:
```bash
cat ~/.ssh/authorized_keys
```

On GitHub, go to your account settings, then "SSH and GPG keys". Click "New SSH key", then copy and paste your ssh key from the cluster. Now you should be able to clone projects from GitHub without having to enter a username and password. For example:

```bash
git clone git@github.com:prestonlab/tesser.git
```


## Optional: set up symlinks and ssh config

There are a lot of filesystems available on TACC, so it can help to have links to simplify accessing them. You can create links using the `ln -s` command. For example:

```bash
ln -s $STOCKYARD2 ~/work  # a link to your main work directory in ~/work
ln -s /corral-repl/utexas/prestonlab/ ~/data
ln -s $SCRATCH ~/scratch
```

On your local machine, you can also save connection settings to make ssh and file transfers easier. Edit your `~/.ssh/config` file to add something like:

```bash
Host frontera
     Hostname frontera.tacc.utexas.edu
     User mortonne
```

Now you can transfer files with much shorter commands. For example, to copy a directory from your local machine to Corral:

```bash
scp -r mydir frontera:data
```


## Running a test job
* `launch 'echo "hello world"' -N 1 -n 1 -p development -r 00:05:00`
  * runs one command that prints "hello world" to output
  * will create a file starting with "launch.o" in your current directory with the output from the job
* `export BATCHDIR="mybatchdir"; slaunch 'echo "{}"' 1:2:3 -N 1 -n 3 -p development -r 00:05:00`
  * runs three commands in parallel on one node
  * the BATCHDIR variable determines where job output will be saved


## Copying data to and from work/scratch

Stampede compute nodes cannot access Corral, so to work with data from Corral you will have to first copy your data to work or scratch. If working on scratch, you will then have to copy your results to Corral or work to save them for long term. The rsync program can make this easier by allowing you to copy just the files you need. Here's an example script:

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


# Lonestar 5

All Lonestar 5 nodes run SuSE 11 and are managed with batch services through native Slurm 15.08. [Slurm](https://slurm.schedmd.com/overview.html) is an open source, fault-tolerant, and highly scalable cluster management and job scheduling system for large and small Linux clusters.

There are a number of different filesystems with different rules; read more about them on the various TACC manuals. From Lonestar5, here are the available filesystems:
* home: $HOME or ~
* work: $WORK environment variable points to where this is for you. Quota starts at 1 TB, but it's possible to get more if you ask nicely and give a good reason.
* scratch: $SCRATCH environment variable. No quota. Can put a lot of data here, but it may get deleted without warning.
* corral: /corral-repl/utexas/prestonlab/

It can be useful to put links to help organize things. This puts a link to the lab's repository on Corral, in your home directory under "data".
```bash
ln -s /corral-repl/utexas/prestonlab $HOME/data
ls /corral-repl/utexas/prestonlab # lists files and directories on Corral
ls ~/data # same thing
ls -l ~ # show all links in your home directory
```

See also [backing up data](https://github.com/prestonlab/wiki/wiki/Data-Backup).


# Software


## IRC Software

To access software managed by the IRC:

```bash
module use /work/IRC/ls5/opt/modules
```

To see available modules that you can load:

```bash
module avail
```


## Lab Software

There is a separate directory with modules that are managed by the lab:

```bash
module use /work/IRC/ls5/opt/local/modules
```

Newer versions of FSL use a new image viewer, fsleyes. This may require tweaks to get running remotely. On Macs, you'll need to first install XQuartz. Then follow these [directions](https://users.fmrib.ox.ac.uk/~paulmc/fsleyes/userdoc/latest/troubleshooting.html#xquartz-fsleyes-doesn-t-start-and-just-shows-an-error) to fix your X windowing configuration. When you ssh into Lonestar or Stampede, use the `-Y` flag to enable X11 forwarding (this allows remote programs to display windows on your screen).
