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

### Manual port of Skyra scans (2023-04, Neal Morton)

USER/Preston Lab/Skyra port

Done before the Vida had support for CMRR sequences, in an attempt to recreate them using Siemens product scans. Not recommended to use, as we now can run the native CMRR sequences, which may have some improvements. Also, CMRR scans can save out single-band reference images, which the product scans do not save out. QC scans using the slice task have been run, and similar SNR to the Vida with CMRR scans was verified.

### Automatic import of Skyra scans (2023-04, Julie DiCarlo)

USER/Preston Lab/kidrep_*.

Done after installing the CMRR multiband sequences. The import seemed to work without problems. QC scans using the slice task have been run, and similar SNR to the Vida with CMRR scans was verified.

### Multiecho scans (2023-04, Neal Morton)

USER/Preston Lab/fMRI/Multiecho

Developed based on the CMRR multiband sequences. Has multiband EPI scans with 3 echoes. Also includes spin-echo based fieldmap scans for unwarping of EPI scans. Also includes higher resolution anatomical scans (T1 MPRAGE and T2 SPACE) with 0.8 mm isometric resolution.
