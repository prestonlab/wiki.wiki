# Information pages

* [Lab TACC Policies](https://github.com/prestonlab/wiki/wiki/Lab-TACC-Policies)
* [Filesystems on TACC](https://github.com/prestonlab/wiki/wiki/Filesystems-on-TACC)
* [Getting started on TACC](https://github.com/prestonlab/wiki/wiki/TACC-startup)

# Lonestar 5

All Lonestar 5 nodes run SuSE 11 and are managed with batch services through native Slurm 15.08. [Slurm](https://slurm.schedmd.com/overview.html) is an open source, fault-tolerant, and highly scalable cluster management and job scheduling system for large and small Linux clusters.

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
