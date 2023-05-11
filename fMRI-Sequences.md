# Existing protocols

Previously used sequences are documented on the lab server under `PrestonLab/BIC/Preston Protocols`.

A subset of these protocols has been tested using a benchmark task (viewing of famous and non-famous faces during a one-back task) on the Skyra in NHB and the Vida in HDB, scanning the same person. These datasets are available in standard BIDS format on Corral under `/corral/utexas/prestonlab/scanner_qc`.

# Modifying existing protocols

* [Recording of protocol development at the Vida](https://utexas.box.com/s/q1i25h7acchuw48pwdgfhutzyth0aeth)

# Documentation

Manuals and general tips
* [Siemens fMRI user guide](https://github.com/prestonlab/wiki/blob/master/fMRI_UserGuide.pdf) (pdf)
* [Siemens MR reference handbook](https://github.com/prestonlab/wiki/blob/master/MRReferenceHandbook.pdf) (pdf)
* [Tips on functional imaging of the medial temporal lobe](https://github.com/prestonlab/wiki/blob/master/epi_guide.pdf) (pdf)
* [pratiCal fMRI blog](https://practicalfmri.blogspot.com/)
* [Questions and Answers in fMRI](https://mriquestions.com/index.html)

Specific protocols
* [Simultaneous multi-band BOLD imaging](https://www.cmrr.umn.edu/multiband/) (advanced BOLD scanning protocol from the Minnesota Center for Magnetic Resonance Research)
* [Human connectome project recommendations](https://humanconnectome.org/hcp-protocols-ya-3t-imaging)
* [Human connectome project scan details](https://humanconnectome.org/storage/app/media/documentation/s1200/HCP_S1200_Release_Appendix_I.pdf) (pdf)
* [Multi-echo fMRI](https://tedana.readthedocs.io/en/stable/multi-echo.html)

# Scan development log

## Vida scan development

### Manual port of Skyra scans

USER/Preston Lab/Skyra port

Done by Neal Morton before the Vida had support for CMRR sequences.

### Automatic import of Skyra scans

USER/Preston Lab/kidrep_*.

Done by Julie DiCarlo after installing the CMRR multiband sequences.

### Multiecho scans

USER/Preston Lab/fMRI/Multiecho

Developed by Neal Morton based on the CMRR multiband sequences.
