## Lab software

Currently (as of 2023-05-08), lab software modules on TACC are stored in `/work/03206/mortonne/software/modules`. These modules are designed to use TACC's [Lmod](https://www.tacc.utexas.edu/research/tacc-research/lmod/) system for managing dependencies.

The lab's launch program (developed by Russell Poldrack and Neal Morton) is maintained on the [launch](https://github.com/prestonlab/launch) GitHub repository.

The [archive](https://github.com/prestonlab/archive) project by Neal Morton and Ata Karagoz contains some scripts to help with archiving data. See [data backup](https://github.com/prestonlab/wiki/wiki/Data-Backup) for examples of using `backup_raw.sh` and `split-files`.

Neal Morton's [MindStorm](https://github.com/mortonne/mindstorm) project contains some useful tools for estimating beta series images (see the `betaseries` and `betaseries-bids` scripts) and running representational similarity analysis (see the `mindstorm.prsa` module). Please cite the [repository](https://doi.org/10.5281/zenodo.4248135) if you use it.

## Example of archiving data

- `data/tofu_hr` to `archive/fmri/tofu_hr`
	- create archive on scratch - done
		- `cd ~/data/tofu_hr`
		- `mkdir -p ~/scratch/transfer/tofu_hr`
		- `for d in *; do tar -cvzf /scratch/03206/mortonne/transfer/tofu_hr/${d}.tar.gz $d; done`
	- split files into 10G chunks - done
		- `cd ~/scratch/transfer/tofu_hr`
		- `split-files -b 10G *.tar.gz`
        - sha256sum * > sha256sum.txt
	- copy to Ranch - done
		- `scp -r $SCRATCH/transfer/tofu_hr mortonne@ranch.tacc.utexas.edu:stornext/archive/fmri`
		- (on Ranch) `chmod -R 770 stornext/archive/fmri/tofu_hr`
	- copy to Box - done
		- `lftp -c "open -u [nm25694@eid.utexas.edu](mailto:nm25694@eid.utexas.edu),[password] [ftp.box.com](http://ftp.box.com/); mirror -R $SCRATCH/transfer/tofu_hr Preston_Lab_Data/archive/fmri/tofu_hr"`
	- update data spreadsheet - done
	- delete archive - done
	- delete copy on Corral - done
