# module loading problems

Problem: When running jobs, get errors that say the module command does not exist.

Solution: At the top of the block that loads modules, change the if statement to:

```bash
if [ -z "$__BASHRC_SOURCED__" ] && $(shopt -q login_shell); then
  export __BASHRC_SOURCED__=1
```

# MPI errors

Problem: various errors involving MPI, when running python scripts?

Partial solution: unload the hdf5 package.
