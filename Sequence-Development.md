Scan sequence parameters to look into:
* z-shimming (may help with dropout in VMPFC)
* collecting scans with reversed phase-encoding direction
  * could be used in place of fieldmaps; may avoid artifacts we get in VMPFC when doing fieldmap-based unwarping
  * https://www.sciencedirect.com/science/article/pii/S1053811909012294#fig2
* slice orientation/phase encoding direction

Artifacts to consider:
* ghosting
* eyeball artifacts from baseline scan problems
* banding
