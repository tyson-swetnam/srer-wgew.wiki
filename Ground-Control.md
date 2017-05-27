# SRER Ground Control Point Survey

At the SRER woodland site GCPs were placed throughout the survey area using 0.5 m rebar stakes. Pins were geo-located using a [Trimble R10 GNSS (RTK-GPS)](https://solutions.seilerinst.com/Portals/1/Trimble/TrimbleR10_DS_1012_DataSheetLR.pdf). For the SfM calibration, 20cm black and white circular targets were placed over the center of each pin.

|Location|# GCPs|RMSE<sub>h</sub> (mm)|RMSE<sub>z</sub> (mm)|
|--------|------|---------------------|---------------------|
|SRER|13 per plot|5 - 7|6 - 16|

## WGEW Ground Control Point Surveys

In the Kendall and Lucky Hills sites rebar pins were used for GCP. Their locations were established from [Trimble S6 TotalStation robotic survey](http://trl.trimble.com/docushare/dsweb/Get/Document-208580/022543-098L_TrimbleS6_DS_0613_LR.pdf) from back azimuth to USGS benchmarks located on the watersheds or Trimble RTK-GPS.

|Location|# GCPs|RMSE<sub>h</sub> (mm)|RMSE<sub>z</sub> (mm)|
|--------|------|---------------------|---------------------|
|Kendall|5|10|10|
|Lucky Hills|7|10|10| 

## Terrestrial laser scanning

At both the WGEW and SRER the [Riegl VZ-400](http://www.riegl.com/uploads/tx_pxpriegldownloads/10_DataSheet_VZ-400_2017-04-24.pdf) terrestrial laser scanner used reflective 1.5 meter (m) tall laser targets placed atop established GCPs.

|Location|# Reflective Targets|Accuracy RMSE (mm)|
|--------|--------------------|------------------|
|Kendall|6|5|
|Lucky Hills|5|5|
|Santa Rita|6|5|

In the Kendall Grassland and Lucky Hill Shrubland the reflective laser targets were placed atop at least surveyed five rebar stakes. The [TLS point clouds](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Lidar-data#terrestrial-laser-scanning) were geo-referenced in [Riegl RiScan software](http://www.riegl.com/products/software-packages/)

## GPS and IMU integrations

Lidar from moving platforms requires an integrated GNSS/IMU (Global Navigation Satellite System/Inertial Motion Unit). GNSS(GPS) and IMU provide the position, rotation, and motion of the scanning platform. Depending on the system used there are variable quantities of uncertainty (error) associated with the measurement location. 

The sUAS use small relatively cheap GNSS units, such as the [ublox](https://www.u-blox.com/en/product/neo-m8-series) and standard [DJI](https://www.dji.com/phantom-4/info)

|sUAS|GPS|Satellite systems|GPS (&plusmn;z)|GPS (&plusmn;h)|Obs (&plusmn;z)|Obs (&plusmn;h)| 
|----|---|-----------------|--------|--------|--------|--------|
|Firefly6|[ublox NEO-M8N](https://www.u-blox.com/sites/default/files/NEO-M8_DataSheet_(UBX-13003366).pdf)| GPS/GLONASS| ±3.0 m | ±2.0 m |NA|NA|
|DJI Phantom4|DJI|GPS/GLONASS|&plusmn;0.5 m |&plusmn;1.5 m|&plusmn;0.1 m|&plusmn;0.3 m|
|DJI Phantom3|DJI|GPS/GLONASS|&plusmn;0.5 m |&plusmn;1.5 m|&plusmn;0.1 m|&plusmn;0.3 m|
|ServiceDrone||GPS/GLONASS|||||
|eBeeAg|?|?|||||

## Aerial lidar

The manned aerial lidar vendors used their own [GCP Surveys](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Lidar-data#manned-aerial-lidar) and reported an uncertainty between &plusmn;6.5 and &plusmn;8 cm RMSE<sub>z</sub> and &plusmn;36 to &plusmn;50 cm RMSE<sub>h</sub>.

The Service Drone with [Velodyne 32 lidar](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Lidar-data#suas-lidar) had an uncertainty between &plusmn;89 cm RMSE<sub>z</sub>.

## SfM

## Firefly6 SfM 

The FireFLY6 GNSS was not integrated with the Sony a6000. To geo-reference the point cloud features visible in the terrestrial lidar or aerial lidar point clouds were used. In cases where surveyed GCPs were not visible, large embedded features like cobbles, road marks, fence posts, or woody snags and stumps were used in CloudCompare [3-point-picking Align tool](http://www.cloudcompare.org/doc/wiki/index.php?title=Align).

## Hand held SfM

The terrestrial SfM from the Sony a6000 and DJI Osmo Zenmuse x3 and x5 did not have any GPS tags associated with the imagery or video. The GCP targets used by the Phantom 4 SfM and surveyed with the Trimble R10 GNSS system were used to georeference the point clouds, as well as the scale bars, when visible in the Agisoft model. For models without suitable GCPs we used the CloudCompare 3-point-picking Align tool.

## eBee SfM

The eBee used onboard GPS for roughly positioning the point cloud; without actual GCPs the output cloud was over 30 meters lower than the ALS or TLS lidar point clouds. The point cloud was translated in CloudCompare using the [translation/rotation] tool(https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/Point-Cloud-Alignment#point-cloud-alignment). 