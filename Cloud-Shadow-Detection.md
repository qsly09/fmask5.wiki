We reprogrammed the MATLAB cloud shadow matching algorithm in Python for Fmask 5.0.0 and later versions, and made several improvements described below:

## Potential Cloud Shadow Layer Identification
Previous versions of the Fmask algorithm identified potential cloud shadow pixels by applying a constant threshold (e.g., 0.02) to the difference between the flood-filled and original images in both the NIR and SWIR bands (Zhu et al, 2015). However, this approach may miss cloud shadows over dark surfaces such as water. To address this limitation, Fmask 5 introduces a relative threshold, calculated as _`(Filled band − Original band) / Filled band`_, with a threshold value of 15%. This means that a pixel is considered a potential cloud shadow if the original reflectance is at least 15% lower than the flood-filled value, allowing more effective detection over dark backgrounds. The 15% threshold was determined through a sensitivity analysis, as shown in Figure 1.
### Figure 1a: Potential Shadow Threshold (Including thermal band for Landsat)
![Figure 1a](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_potential_shadow_threshold_thermal.svg?raw=true)
### Figure 1b: Potential Shadow Threshold (Excluding thermal band for Sentinel-2)
![Figure 1b](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_potential_shadow_threshold_nothermal.svg?raw=true)

## Parameter Refinements
Improved the sensitivity and robustness of the cloud shadow matching process by refining key parameters.


## Penalty Weighting for Uncertain Shadows
Added penalty weights for pixels that are not confidently identified as potential shadow areas, such as water, other cloudy pixels, and those outside the extent of the image.

## Connecting Neighboring Clouds
Enhanced the matching process by connecting nearby cloud pixels that may have been detected as separate clouds, improving continuity.

## CSC Topographic Correction
Integrated topographic correction to adjust cloud shadow detection in areas with varying elevation.

## Other
TBD