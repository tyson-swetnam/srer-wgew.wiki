# Measurement Uncertainty

[Uncertainty of Measurements](http://www.webassign.net/question_assets/unccolphysmechl1/measurements/manual.html)

Instrument measurement uncertainty, defined by the absolute precision of the equipment in use. 

For example, the divergence of the laser beam from the lidar instruments establishes the minimum pulse diameter at a given distance from the instrument.

|Instrument|Mapping unit size|Source|
|----------|-----------------|------|
|ALS-50|13.5 cm|Leica Spec|
|ALS-70|13.5 cm|Leica Spec|
|Velodyne 32|2 cm|Velodyne Spec|
|Riegl VZ-400|3-6 mm|Reigl Spec|
|Sensefly eBee MultiSPEC|15 cm|measured|
|DJI Phantom 4|1 cm|measured|
|FireFLY6 Sony a6000|1 cm|measured|
|Handheld Sony a6000|1-5 mm|measured|
|DJI Osmo Zenmuse x3/x5|1-5 mm|measured|

The terrestrial lidar (~3-6 mm) is the most precise piece of equipment, while the aerial lidar (~13.5 cm pulse diameter) and eBee SfM (~15 cm pixels) are the least precise.
 
For the SfM point cloud reconstructions the nominal pixel size is the minimum spatial extent resolvable by the SfM algorithm.

# Location Uncertainty

Location uncertainty is defined as the accuracy of determining a location based on the survey equipment or GNSS. For example, the absolute position of the GNSS + IMU on board the aircraft flying manned aerial lidar and sUAS lidar only have one or a few measurements from the same position and is only resolvable to within a meter in XYZ space, while the Trimble R10 RTK-GPS uses thousands of measurements from a static point to improve its positional accuracy, and the Trimble S6 Robotic total station uses high resolution angular precision. 

The values provided below are gleaned from the vendor reports, which used known surfaces (e.g. runways), USGS benchmarks, and survey points to establish their uncertainty. In the case of the sUAS Velodyne 32, [Sankey et. al. (2017)](http://onlinelibrary.wiley.com/doi/10.1002/rse2.44/full) reported the RMSE for the instrument over WGEW.

|Instrument|Nominal Accuracy|Source|
|----------|--------------------|------|
|ALS-50|6.4 cm (z), 50 cm (xy)|Sanborn Vendor report|
|ALS-70|8 cm (z), 36 cm(xy)|Woolpert Vendor report|
|Velodyne 32|89 cm (z), 55 cm (xy)|Velodyne Spec|
|Riegl VZ-400|1 cm|Trimble R10 Spec|
|Sensefly eBee MultiSPEC|100 cm (z), 150 cm (h)|estimated|
|DJI Phantom 4|1-10 cm|estimated|
|FireFLY6 Sony a6000|1-15 cm|estimated|
|Handheld Sony a6000|1-15 mm|estimated|
|DJI Osmo Zenmuse x3/x5|1-5 mm|estimated|

# Error

Errors of lidar systems are associated with the GPS/INS, distance, and angle.

Intensity is assumed to be proportional to object / surface reflectance and beam energy. 
 
[ASPRS Horizontal Accuracy Reporting for lidar](https://www.asprs.org/a/society/committees/standards/Horizontal_Accuracy_Reporting_for_Lidar_Data.pdf)

[Favorskaya and Jain (2017) Handbook on Advances in Remote Sensing and Geographic Information Systems (paywall)](https://link.springer.com/content/pdf/10.1007/978-3-319-52308-8.pdf)

# Bias

Because of error in the GNSS we found that the aerial lidar data and the sUAS SfM point clouds had inherent bias. These biases were corrected by using CloudCompare's 3-point-picking tool.