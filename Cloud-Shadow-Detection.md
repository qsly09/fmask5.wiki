We reprogrammed the MATLAB cloud shadow matching algorithm in Python for Fmask 5.0.0 and later versions, and made several improvements described below:

## Potential Cloud Shadow Layer Identification
Previous versions of the Fmask algorithm identified potential cloud shadow pixels by applying a constant threshold (e.g., 0.02) to the difference between the flood-filled and original images in both the NIR and SWIR bands (Zhu et al, 2015). However, this approach may miss cloud shadows over dark surfaces such as water. To address this limitation, Fmask 5 introduces a relative threshold, calculated as _`(Filled band − Original band) / Filled band`_, with a threshold value of 15% ([Figure 1](#figure1)). This means that a pixel is considered a potential cloud shadow if the original reflectance is at least 15% lower than the flood-filled value, allowing more effective detection over dark backgrounds ([Figure 2](#figure2)).

<a name="figure1"></a>

![Figure 1](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_potential_shadow_threshold.svg?raw=true)
Figure 1: Threshold of identifying potential cloud shadow. The optimal threshold is 0.15 for both Landsat and Sentinel-2.

<a name="figure2"></a>

![Figure 2](https://github.com/qsly09/fmask5/blob/main/figure/figure_example_shadow_ocean.svg?raw=true)
Figure 2: Subset of Fmask-UPL cloud and cloud shadow mask. Image ID: LC08_L1TP_006051_20170706_20200903_02_T1.

## Minimum similarity
The minimum similarity threshold is primarily used to reduce false positives in cloud shadow matching. Previous versions of Fmask used a value of 0.3 [(Zhu and Woodcock, 2012)](https://doi.org/10.1016/j.rse.2011.10.028), but we recalibrated this parameter to 0.1 to minimize omission errors ([Figure 3](#figure3)). Note: Omission errors of cloud shadows are more serious than commission because cloud shadows typically cover small, localized areas, and their commission has minimal impact on the overall accuracy of cloud and shadow detection for the entire imagery.

<a name="figure3"></a>

![Figure 3](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_minimum_similarity.svg?raw=true)
Figure 3: Minimum similarity of identifying cloud shadow. The optimal threshold is 0.1 for both Landsat and Sentinel-2.


## Connecting Neighboring Clouds
Enhanced the matching process by connecting nearby cloud pixels that may have been detected as separate clouds, improving continuity ([Figure 4](#figure4)).

<a name="figure4"></a>

![Figure 4](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_dilation_connect_clouds.svg?raw=true)
Figure 4: Dilation size of collecting clouds for shadow matching. The optimal threshold is 3 for both Landsat and Sentinel-2.

## Penalty Weighting for Uncertain Shadows
Penalty weights were added for pixels not confidently identified as potential shadow areas, such as water, other clouds, or pixels outside the image extent, to reduce false matches when shadows fall on these uncertain regions ([Figure 5](#figure5)).

<a name="figure5"></a>

![Figure 5](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_penalty.svg?raw=true)
Figure 5: Penalty weight for uncertain potential shadow pixels. The optimal threshold is 0.9 for both Landsat and Sentinel-2.

## Downsampling Cloud to Match Shadows
To speed up the cloud-shadow matching process, Fmask 5 uses a downsampling method that selects a fixed number of cloud pixels instead of using all of them. This helps reduce computation while keeping good accuracy.

We found that using 80,000 randomly selected cloud pixels (static seed=42) works well for both Landsat and Sentinel-2 images ([Figure 6](#figure6)). This number is enough to represent different cloud types and sizes without slowing down the process too much.

<a name="figure6"></a>

![Figure 6](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_sampling.svg?raw=true)
Figure 6: Sampling number of matching cloud shadows. The optimal threshold is 80,000 for both Landsat and Sentinel-2.

## Dilation Size for Cloud Shadow
Fmask 5 uses a dilation step to fill gaps or holes in the projected cloud shadow areas, helping not only to ensure that detected shadows match the actual shadow locations more accurately, but also to reduce the omission of shadows, especially in regions with complex terrain or varying sun angles. To minimize omission errors below 25%, Fmask 5 uses five-pixel dilation for cloud shadow at default ([Figure 7](#figure7)).

<a name="figure7"></a> 
 
![Figure 7](https://github.com/qsly09/fmask5/blob/main/figure/figure_test_shadow_dilation.svg?raw=true)
Figure 7: Dilation size for cloud shadow. Five is chosen to make the omission errors below 25% for both Landsat and Sentinel-2.

## Other
- Integrated CSC Topographic Correction [(Gu, D. et al., 1998)](https://doi.org/10.1016/S0034-4257(97)00177-6) to replace CSC+C [(Qiu, S., et al., 2017)](https://doi.org/10.1016/j.rse.2017.07.002), considering computational efficiency.
- Revised double projection processing flow, but the logistics are the same as [(Qiu, S., et al., 2017)](https://doi.org/10.1016/j.rse.2017.07.002).
- Made minor adjustments to satisfy the Python language

## L8BIOME Shadow Reference Dataset
The analyses shown on this page were based on the [L8BIOME Landsat Shadow Reference Dataset](https://landsat.usgs.gov/landsat-8-cloud-cover-assessment-validation-data). We used the Landsat data but excluded the thermal band during shadow matching to test the shadow detection for Sentinel-2. There are a total of 28 Landsat images (including shadow reference layer):

<details>
  <summary>Click to see the image list</summary>
  <ul>
    <li>LC08_L1GT_001011_20140321_20200911_02_T2</li>
    <li>LC08_L1GT_006010_20140527_20200911_02_T2</li>
    <li>LC08_L1GT_025002_20140820_20200911_02_T2</li>
    <li>LC08_L1GT_102080_20140410_20200911_02_T2</li>
    <li>LC08_L1GT_215071_20130601_20200913_02_T2</li>
    <li>LC08_L1TP_001073_20130419_20200913_02_T1</li>
    <li>LC08_L1TP_007066_20140822_20200911_02_T1</li>
    <li>LC08_L1TP_016050_20140210_20200911_02_T1</li>
    <li>LC08_L1TP_020046_20140105_20200912_02_T1</li>
    <li>LC08_L1TP_029037_20130914_20200913_02_T1</li>
    <li>LC08_L1TP_032038_20131005_20200913_02_T1</li>
    <li>LC08_L1TP_064045_20140210_20200911_02_T1</li>
    <li>LC08_L1TP_098071_20140124_20200912_02_T1</li>
    <li>LC08_L1TP_101014_20140708_20200911_02_T1</li>
    <li>LC08_L1TP_113063_20140829_20200911_02_T1</li>
    <li>LC08_L1TP_122031_20140727_20200911_02_T1</li>
    <li>LC08_L1TP_131018_20130418_20200913_02_T1</li>
    <li>LC08_L1TP_149043_20140521_20200911_02_T1</li>
    <li>LC08_L1TP_162043_20140313_20200911_02_T1</li>
    <li>LC08_L1TP_162058_20140414_20200911_02_T1</li>
    <li>LC08_L1TP_164050_20130628_20200912_02_T1</li>
    <li>LC08_L1TP_175051_20130727_20200912_02_T1</li>
    <li>LC08_L1TP_175062_20131031_20200912_02_T1</li>
    <li>LC08_L1TP_177026_20130911_20200912_02_T1</li>
    <li>LC08_L1TP_182030_20140629_20200911_02_T1</li>
    <li>LC08_L1TP_191018_20130828_20200912_02_T1</li>
    <li>LC08_L1TP_193045_20130506_20200913_02_T1</li>
    <li>LC08_L1TP_229057_20140521_20200911_02_T1</li>
  </ul>
</details>