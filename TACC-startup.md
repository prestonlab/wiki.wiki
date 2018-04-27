Things to try to start out:

* upload data to Corral using scp ("secure copy")
    scp -r user@remotehost.edu:/some/directory /some/local/directory

* set up your .bashrc file to load fslview; open fslview and view an image from your data

* clone the FAT github repository in your home directory under $HOME/analysis

    git clone git@github.com:whatever creates a directory in my current folder named whatever, and drops the contents of 
      the Git repository into that folder.

    Add path to cloned git repository to your path variable: 
    >> PATH=$PATH:/directory/to/cloned/git/repository

* create symlinks to navigate easily between directories: 
    >> ln -s /path/to/file /path/to/symlink
    e.g., ln -s /usr/bin/skype ~/Desktop/ --> creates a symlink for skype on your desktop
