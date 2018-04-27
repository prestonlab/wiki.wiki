# Filtering

Filtering is confusing in FSL, because sometimes width is given as sigma, and sometimes as FWHM, and sometimes in volumes and other times in seconds; and often documentation of which should be specified is unclear. Below are notes on how cutoff frequency is represented at various stages. Generally, high-level interfaces use FWHM in s, while low-level functions use sigma in volumes.

* High-pass filtering is done using `fslmaths -bptf [cutoff] -1`. The cutoff is given in sigma (volumes).
* FEAT GUI: High pass filter cutoff (s). Same as the fmri(paradigm_hp) field in the FSF file.
* feat: before temporal filtering, functional images are called prefiltered_func_data. For 64 s in FEAT GUI, with a 2 s TR, uses `fslmaths [image] -bptf 16.0 -1`.
* Therefore, the FEAT GUI must take FWHM. 64 s FWHM ~= 32 s sigma = 16 vol sigma. Apparently FSL uses exactly 1/2 as the FWHM to sigma conversion factor internally (it's actually closer to 1/2.4).
* To convert between FWHM in s to sigma in volumes, use: sigma (vol) = FWHM (s) / 2 / TR (s)
* For example, for a TR of 2 s, to use FWHM=128 s, use sigma=32 vol in fslmaths or smooth_susan.
* Red bar in Feat model display: white lines indicate 10 vol increments. The red bar indicates FWHM in volumes.

# Smoothing

In contrast to temporal filtering, spatial filtering uses a much more precise conversion between sigma and FWHM. Specifying 3.4 mm FWHM in Feat leads to actually using 1.44373673036 mm as sigma, meaning the internal conversion factor from sigma to FWHM is 2.355 (rather than exactly 2 as in temporal filtering).

In FEAT, smoothing happens before filtering. To reproduce the smoothing and filtering that happens in FEAT, outside of FEAT, you can use smooth_susan (set the fwhm to what you would use in the FSF file) for smoothing that will preserve the edge of the brain.