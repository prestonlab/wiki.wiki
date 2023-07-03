# Existing protocols

Previously used sequences are documented on the lab server under `PrestonLab/BIC/Preston Protocols`.

A subset of these protocols has been tested using a benchmark task (viewing of famous and non-famous faces during a one-back task) on the Skyra in NHB and the Vida in HDB, scanning the same person. These datasets are available in standard BIDS format on Corral under `/corral/utexas/prestonlab/scanner_qc`.

# Training Videos

* [Recording of protocol development at the Vida](https://utexas.box.com/s/tbiw5m0kt0m8kzkhnl6h7ehnvdbrtjh5)

# Documentation

Manuals and general tips
* [Siemens fMRI user guide](https://github.com/prestonlab/wiki/blob/master/fMRI_UserGuide.pdf) (pdf)
* [Siemens MR reference handbook](https://github.com/prestonlab/wiki/blob/master/MRReferenceHandbook.pdf) (pdf)
* [Tips on functional imaging of the medial temporal lobe](https://github.com/prestonlab/wiki/blob/master/epi_guide.pdf) (pdf)
* [pratiCal fMRI blog](https://practicalfmri.blogspot.com/)
* [Questions and Answers in MRI](https://mriquestions.com/index.html)

Specific protocols
* [Simultaneous multi-band BOLD imaging](https://www.cmrr.umn.edu/multiband/) (advanced BOLD scanning protocol from the Minnesota Center for Magnetic Resonance Research)
* [Human connectome project recommendations](https://humanconnectome.org/hcp-protocols-ya-3t-imaging)
* [Human connectome project scan details](https://humanconnectome.org/storage/app/media/documentation/s1200/HCP_S1200_Release_Appendix_I.pdf) (pdf)
* [Multi-echo fMRI](https://tedana.readthedocs.io/en/stable/multi-echo.html) (includes information about parameters of prior multi-echo studies)

BOLD EPI tips from practiCal fMRI
* [Starting points for SMS EPI I](https://practicalfmri.blogspot.com/2016/02/starting-points-for-sms-epi-at-3-t.html)
* [Starting points for SMS EPI II](https://practicalfmri.blogspot.com/2016/06/starting-points-for-sms-epi-at-3-t-part.html)
* [Multi-echo EPI](https://practicalfmri.blogspot.com/2012/12/review-differentiating-bold-from-non.html)

Gradient nonlinearity distortion correction
![Distortion correction examples showing "bulging" and correction.](https://github.com/prestonlab/wiki/blob/master/distortion_correction.png)

# Scan development log

## Vida scan development

### Test of existing Skyra scans

Scan QC data were collected using the famous faces task on the Skyra using our existing 1.7 mm iso 2 s TR BOLD scans. QC data are on corral: `scanner_qc/rawdata/sub-01S`.

### Manual port of Skyra scans (2023-04, Neal Morton)

USER/Preston Lab/fMRI/Skyra port

Done before the Vida had support for CMRR sequences, in an attempt to recreate them using Siemens product scans. Not recommended to use, as we now can run the native CMRR sequences, which may have some improvements. Also, CMRR scans can save out single-band reference images, which the product scans do not save out. QC scans using the famous faces task have been run, and similar SNR to the Vida with CMRR scans was verified. QC data are on Corral: `scanner_qc/rawdata/sub-01V`.

### Automatic import of Skyra scans (2023-04, Julie DiCarlo)

USER/Preston Lab/fMRI/kidrep_*.

Done after installing the CMRR multiband sequences. The import seemed to work without problems. QC scans using the slice task have been run, and similar SNR to the Vida with CMRR scans was verified. QC data are on Corral: `scanner_qc/rawdata/sub-01M`.

### Multiecho scans (2023-04, Neal Morton)

USER/Preston Lab/fMRI/Multiecho

Developed based on the CMRR multiband sequences. Has multiband EPI scans with 3 echoes. Also includes spin-echo based fieldmap scans for unwarping of EPI scans. Also includes higher resolution anatomical scans (T1 MPRAGE and T2 SPACE) with 0.8 mm isometric resolution.

Conclusions from initial analysis of test data using the slice task:
* T1 MPRAGE 0.8 mm iso: looks great; should improve FreeSurfer reconstruction accuracy, especially in separating gray matter and dura matter. 
  * Recommended for adults, but maybe not for kids given that they are more likely to move during the scan and cause artifacts. Huth's lab uses a MEMPRAGE protocol instead; that might be worth looking into as an alternative. But this is a solid scan for cortical segmentation and anatomical registration.
* T2 SPACE 0.8 mm iso: looks good for the most part, but looks a bit noisier than the 1 mm version. May need further development, but if used in a study, can always fall back to just using the T1 MPRAGE if quality is poor. May improve FreeSurfer reconstruction somewhat if available, but test results were mixed. For some reason, FreeSurfer cuts the cortical boundaries very close when using the highres T2 images, resulting in unrealistically thin cortical ribbons.
  * Optional (if time is available); may need development to optimize it. The highres T1 MPRAGE is probably enough by itself.
* Spin-echo EPI fieldmap: looks great, with less noise outside of the brain compared to phase difference fieldmaps. Unwarping using fMRIPrep appears to be accurate. Will have a better sense of this after running secondary analysis. 
  * Provisionally recommended.
* Multi-echo EPI BOLD: single-band images look great, but the multi-band scans are very poor SNR. It looks like signal is good in areas nearer to the head coils; I believe that is consistent with problems with GRAPPA, which has a higher factor than we've used before (3 compared to 2). Multi-echo is likely untenable on the Vida. 
  * Not recommended for use. A similar protocol with a lower GRAPPA factor will likely be workable on the Prisma.

QC data are on Corral: `scanner_qc/rawdata/sub-01E`.

### Zoo task scan development (2023-05, Neal Morton and Omer Ashmaig)

This set of scans are a combination of the lab's 1.7 mm iso EPI protocol and recently developed anatomical scans. It includes:

* T1 MPRAGE 0.8 mm iso (recently developed)
* T2 coronal (ported from Skyra)
* Phase-difference fieldmap (ported from Skyra; included while still evaluating the spin-echo protocol)
* Spin-echo EPI fieldmap (recently developed)
* EPI BOLD (ported from Skyra)

3D distortion correction is enabled for all scans.

### Plans for Prisma scan optimization (2023-06)

The main plan is to run different versions of EPI scans, including multi-echo EPI scans. It may also be worthwhile to look into using a MEMPRAGE scan instead of an MPRAGE. The Huth lab may have advice on this last point. The FreeSurfer developers publish a protocol that we could use, but it requires signing some agreement. Multiple labs at UT may be interested in multi-echo EPI development; the Dunsmoor lab in particular has expressed interest in the results of our development work.

Scan parameters to consider varying:
* GRAPPA - speeds up within-slice acquisition time, but can cause strange artifacts. Alex Huth advises against using this.
* Phase partial Fourier - also speeds up within-slice acquisition time, at the expense of SNR.
* Multiband factor - advice on this varies. The HCP project says up to 6 is probably fine. Others recommend lower factors (Huth uses MB=2)
* Multiecho - it may be possible to add an initial early echo without much tradeoff. Adding a third late echo may involve more tradeoffs. Hopefully the Prisma's gradients will allow for an early echo and low echo spacing.

These parameters will jointly determine possible spatial and temporal resolution.
* If you need hippocampal subfields, use 1.7 mm scans. If you won't be looking into subfields, consider using lower spatial resolution (2 mm or 2.5 mm)
* Higher temporal resolution makes it cleaner to regress out confound signals, but it requires tradeoffs in SNR. May not be worth it.
