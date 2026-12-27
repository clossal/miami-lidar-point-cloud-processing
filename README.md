# Miami E000 LiDAR

A roofline is easy to spot in a point cloud. Its elevation alone won’t tell you the height of the building. I used a subset of the 2021 Miami-Dade airborne survey to look at what the laser returns and their stored labels could establish.

![Upwork portfolio cover showing the Miami E000 point cloud](00_thumbnail.png)

## Explore the returns

Compare the [elevation view](pointcloud_elevation.png) with the [classification view](pointcloud_classification.png). Both render every point in the selected subset at equal scale on all three axes. The elevation colors span −0.11 to 30.74 m relative to NAVD88. The second view uses source LAS labels. Those classifications have not been independently ground-truthed.

## What was checked

I checked the selected compressed nodes against the R4 inventory using SHA-256 and decoded point counts. The 36 nodes contain 1,615,452 points; the root overview is excluded. Rounding XYZ to 0.01 m identified 303 repeated groups involving 606 observations. I retained them all.

These are the original R2 portfolio images. This visual evidence release does not include the node archive or processing environment. The totals describe the selected subset, not countywide coverage or present-day conditions.

Data: 2021 Miami-Dade ITD Lidar, distributed by NOAA Office for Coastal Management. NOAA lists the source data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Figures are Clossal’s project renderings. [Dataset record](https://www.fisheries.noaa.gov/inport/item/76028/full-list) · [Case study](https://clossal.dev/case-study-miami-e000)
