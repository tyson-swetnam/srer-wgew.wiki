## GPS and IMU integrations

Lidar from moving platforms requires an integrated GNSS/IMU (Global Navigation Satellite System/Inertial Motion Unit). GNSS(GPS) and IMU provide the position, rotation, and motion of the scanning platform. Depending on the system used there are variable quantities of uncertainty (error) associated with the measurement location. 

The sUAS use small relatively cheap GNSS units, such as the [ublox](https://www.u-blox.com/en/product/neo-m8-series) and standard [DJI](https://www.dji.com/phantom-4/info)

|sUAS|GPS|Satellite systems|GPS (&plusmn;z)|GPS (&plusmn;h)|Obs (&plusmn;z)|Obs (&plusmn;h)| 
|----|---|-----------------|--------|--------|--------|--------|
|Firefly6|[ublox NEO-M8N](https://www.u-blox.com/sites/default/files/NEO-M8_DataSheet_(UBX-13003366).pdf)| GPS/GLONASS| ±3.0 m | ±2.0 m |NA|NA|
|DJI Phantom4||GPS/GLONASS|&plusmn;0.5 m |&plusmn;1.5 m|&plusmn;0.1 m|&plusmn;0.3 m|
|DJI Phantom3||GPS/GLONASS|&plusmn;0.5 m |&plusmn;1.5 m|&plusmn;0.1 m|&plusmn;0.3 m|
|ServiceDrone||GPS/GLONASS|||||
|eBeeAg|?|?|||||

## SRER Ground Control Point Survey

At the SRER woodland site GCPs were placed throughout the survey area using 0.5 m rebar stakes. Pins were geo-located using a Trimble RTK-GPS. For the SfM calibration, 20cm black and white circular targets were placed over the center of each pin.

|Location|# GCPs|RMSE h|RMSE z|
|--------|------|------|------|
|SRER|13 per plot|5 - 7 mm|6 - 16 mm|

## WGEW Ground Control Point Surveys

In the Kendall and Lucky Hills sites GCP, i.e. rebar pins, locations were established from TotalStation robotic survey from back azimuth to USGS benchmarks located on the watersheds or Trimble RTK-GPS.

|Location|# GCPs|RMSE h|RMSE z|
|--------|------|------|------|
|Kendall|5|?|?|
|Lucky Hills|7|?|?| 

## Terrestrial laser scanning

At both the WGEW and SRER the Riegl VZ-400 terrestrial laser scanner used reflective 1.5 meter (m) tall laser targets placed atop established GCPs.

In the Kendall Grassland and Lucky Hill Shrubland the reflective laser targets were placed atop at least surveyed five rebar stakes. The [TLS point clouds](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Lidar-data#terrestrial-laser-scanning) were georeferenced in [Riegl RiScan software](http://www.riegl.com/products/software-packages/)

TLS point cloud density ranged from ~10 ppsm at points far from the scan locations to over 5,000 ppsm in areas between scan set ups.

## Aerial lidar

The aerial lidar vendors used their own [GCP Surveys](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Lidar-data#projection-and-instrument-uncertainty).

## Firefly6 SfM and Terrestrial SfM

The terrestrial SfM from the Sony a6000 and DJI Osmo Zenmuse x3 and x5 did not use any onboard GPS. Their geo-locations referenced any GCPs which were visible in point clouds or features referenced from other point clouds (TLS, sUAS), typically at least two GCPs were visible per terrestrial sfm cloud. In cases where GCPs were not visible, large embedded features like cobbles, road marks, fence posts, or woody snags and stumps were used.

## eBee SfM

The eBee used onboard GPS for positioning the point cloud; without ground control the output cloud was over 30 meters lower than the ALS or TLS lidar point clouds. The point cloud was [adjusted in CloudCompare](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Point-Cloud-Alignment#point-cloud-alignment) using the translation/rotation tool. 