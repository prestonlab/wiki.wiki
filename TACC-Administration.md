## Lab software

Currently (as of 2023-05-08), lab software modules on TACC are stored in `/work/03206/mortonne/software/modules`.

The lab's launch program (developed by Russell Poldrack and Neal Morton) is maintained on the [launch](https://github.com/prestonlab/launch) GitHub repository.

Neal Morton's [MindStorm](https://github.com/mortonne/mindstorm) project contains some useful tools for estimating beta series images (see the `betaseries` and `betaseries-bids` scripts) and running representational similarity analysis (see the `mindstorm.prsa` module).

## Example of archiving data

- `data/tofu_hr` to `archive/fmri/tofu_hr`
	- move `all_coronal_mean_brain.nii.gz` to new template subdirectory for easier archiving
	- create archive on scratch - done
		- `cd ~/data/tofu_hr`
		- `mkdir -p ~/scratch/transfer/tofu_hr`
		- `for d in *; do tar -cvzf /scratch/03206/mortonne/transfer/tofu_hr/${d}.tar.gz $d; done`
	- split files into 10G chunks - done
		- `cd ~/scratch/transfer/tofu_hr`
		- `split-files -b 10G *.tar.gz`
	- copy to Ranch - done
		- `scp -r $SCRATCH/transfer/tofu_hr mortonne@ranch.tacc.utexas.edu:stornext/archive/fmri`
		- `chmod -R 770 stornext/archive/fmri/tofu_hr`
	- copy to Box - done
		- `lftp -c "open -u [nm25694@eid.utexas.edu](mailto:nm25694@eid.utexas.edu),[password] [ftp.box.com](http://ftp.box.com/); mirror -R $SCRATCH/transfer/tofu_hr Preston_Lab_Data/archive/fmri/tofu_hr"`
	- update data spreadsheet - done
	- delete archive - done
	- delete copy on Corral
		- could not delete some files, despite the permissions changes that TACC support made. I'm not sure why, as the files seem to be writeable to my group
