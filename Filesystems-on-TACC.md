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
