# Aerial Lidar data 

### Projection and instrument uncertainty

The values provided below are mostly from the vendor reports which used known surfaces (e.g. runways) and ground control surveys to establish uncertainty. In the case of the sUAS Velodyne 32, [Sankey et. al. (2017)](http://onlinelibrary.wiley.com/doi/10.1002/rse2.44/full) reported the RMSE for the instrument over WGEW.

|Location|Vendor Lidar Report|Ground Survey Report|
|--------|-------------------|--------------------|
|Santa Rita| [Sanborn lidar campaign 2011](http://de.cyverse.org/dl/d/43928A39-979D-4136-B112-06BAC7D0DE70/PAG2011_LidarCampaign_ReportofSurvey_2_17_12.pdf)|[Pima County 2012 Vertical Accuracy Report](http://de.cyverse.org/dl/d/A539EFFA-C8CD-4704-A751-1DD9F48E6160/PAG2011_LidarVerticalAccuracy_Report.pdf)|
|Walnut Gulch|[Woolpert lidar campaign 2016](http://de.cyverse.org/dl/d/0F745E76-68B1-4ECF-BA49-9C281C3D8125/ARS-USDA_AZ_WALNUT_GULCH_QL1_LIDAR_REPORT.pdf)|[Woolpert 2015 Vertical Accuracy Report](http://de.cyverse.org/dl/d/E6FF1C67-6763-48CB-B647-7784D033DF84/ARS-USDA-AZ-WALNUT-GULCH-QL1-LIDAR_SURVEY_REPORT_12-3-2015.pdf)|

##### Table: aerial lidar details and instrument uncertainty (GPS + IMU).  

|Location|Date|LAS version|Projection|ESPG|RMSE_z [cm]|RMSE_h [cm]|mean PPSM (p/m^2)|max PPSM|
|--------|----|-----------|----------|----|-----------|-----------|-----------------|--------|
|[WGEW](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/blob/master/lidar/wgew_2015_lidar_ftp.txt)|9/16-18/2015|1.4|WGS84 UTM Zone 12N|26912|&plusmn;9.6|&plusmn;100|8 - 12|34|
|[SRER](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/blob/master/lidar/srer_2011_lidar_ftp.txt)|4/10/2011|1.2|NAD83 State Plane HARN Arizona Central, NAVD88|2223|&plusmn;6.4|&plusmn;100|8 - 13|25|
|[Lucky Hills Velodyne 32]()|10/8/2015|1.2|WGS84 UTM Zone 12N|26912|&plusmn;169|&plusmn;55|37|104|
|[Kendall Grassland Velodyne 32]()|10/8/2015|1.2|WGS84 UTM Zone 12N|26912|&plusmn;89|&plusmn;55|35|115|

# Terrestrial laser scanning

The TLS point clouds were geo-referenced in [Riegl RiScan software](http://www.riegl.com/products/software-packages/)

TLS point cloud density ranged widely from <10 ppsm in areas far from the scanner, to over 6,000 ppsm in areas between scan set ups. Areas immediately around the scan units had up to 80,000 ppsm.

The TLS sites on the WGEW used GCPs which were located using TotalStation and back azimuth measurement from USGS benchmarks.

|Location|Date|Projection|ESPG|RMSE_z [cm]|RMSE_h [cm]|
|--------|----|----------|----|-----------|-----------|
|Lucky Hills Shrubland|10/1/2015|WGS84 UTM Zone 12N|26912|&plusmn;1|&plusmn;2|
|Kendall Grassland|9/24/2015|WGS84 UTM Zone 12N|26912|&plusmn;1|&plusmn;2|
|Kendall Grassland|10/9/2015|WGS84 UTM Zone 12N|26912|&plusmn;1|&plusmn;2|
|Santa Rita Woodland|8/25/2016|WGS84 UTM Zone 12N|26912|&plusmn;1|&plusmn;2|
|Santa Rita Woodland|9/30/2016|WGS84 UTM Zone 12N|26912|&plusmn;1|&plusmn;2|