# Miami LiDAR Point Cloud Processing

A roofline is easy to spot in a point cloud. Its elevation alone won’t tell you the height of the building. I used the E000 subset of the 2021 Miami-Dade airborne survey to look at what the laser returns and their stored labels could establish.

![Upwork portfolio cover showing the Miami E000 point cloud](00_thumbnail.png)

## Explore the returns

Start with the rooftops in the elevation view. All three axes use the same scale. The colors span −0.11 to 30.74 m relative to NAVD88.

![Oblique point cloud of Miami-Dade buildings and vegetation colored by elevation](pointcloud_elevation.png)

Now find the same roofs in the classification view. The points haven’t moved; their colors come from the survey’s LAS labels. Both views use every point in the selected subset. I haven’t independently ground-truthed the classes.

![The same laser returns colored by source class, with a legend for buildings, ground and vegetation](pointcloud_classification.png)

## What was checked

I checked the selected compressed nodes against the R4 inventory using SHA-256 and decoded point counts. The 36 nodes contain 1,615,452 points; the root overview is excluded. Rounding XYZ to 0.01 m identified 303 repeated groups involving 606 observations. I retained them all.

These are the original R2 portfolio images. This visual evidence release does not include the node archive or processing environment. The totals describe the selected subset, not countywide coverage or present-day conditions.

Data: 2021 Miami-Dade ITD Lidar, distributed by NOAA Office for Coastal Management. NOAA lists the source data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Figures are Clossal’s project renderings. [Dataset record](https://www.fisheries.noaa.gov/inport/item/76028/full-list) · [Case study](https://clossal.dev/case-study-miami-e000)
