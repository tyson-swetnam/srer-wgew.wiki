For easier point cloud viewing and editing a GPU video card is strongly encouraged.

The point cloud data were initially in different [datums and projections](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/sfm#suas-sfm), depending on the vendor and delivery specification.
 
When these data are loaded for the first time together in CloudCompare the differences in their horizontal and vertical positions are obvious. To align datasets that are rotationally offset we used the interactive [Rotation/Translation tool](http://www.cloudcompare.org/doc/wiki/index.php?title=Interactive_Transformation_Tool).

We did not modify the scale of the point clouds  from the TLS, ALS, or sUAS SfM w/ GPS.
We did modify the scale of sUAS and handheld SfM generated from the a6000 and DJI Osmos, which did not have geo-location data from the field tagged to the image EXIFs.

For all of our analyses we use ground control points when available. When GCPs were not available, 
we used the TLS point cloud as a first order reference in CloudCompare using [3-point picking](http://www.cloudcompare.org/doc/wiki/index.php?title=Point_picking) and then [Fine alignment](http://www.cloudcompare.org/doc/wiki/index.php?title=ICP).

## Point Cloud Density 

We calculated point cloud densities within the AOI for the study area. For the terrestrial lidar we calculated these values in the area immediately around the scan locations; for areas further away the point density drops off toward zero.

* Load the point cloud
* Select Tools > Other > Density

|Parameter|Selection|
|---------|---------|
|Method|Precise|
|radius|0.5642|
|Output|Surface Density|

This will calculate the density of the surface area equivalent to 1 m<sup>2</sup>. 

To view the histogram: Edit > Scalar Fields > Show Histogram

![](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/blob/master/img/kendall_tls_surface_density.png)

## Estimating Height above ground level (agl)
![](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/blob/master/img/kendall_grass_als_side_agl.png)

* Load the .bin file or .las/.laz files into CloudCompare
* Select the Cloth Simulation Filter (CSF) tool (Zhang et al. 2016) and generate ground points from the aerial lidar.

|CSF Settings|General Parameter|
|------------|-----------------|
|Scene|Steep slope|
|Slope Processing|**X**|

|CSF Settings|Advanced Parameter|
|------------|------------------|
|Cloth Resolution|1 m|
|Max Iterations|500|
|Classification threshold|0.1 m|

* Open the cloud-to-cloud distance tool (Tools > Distance > Cloud/Cloud)
* Select the 'Compared' cloud as the terrestrial lidar or SfM point cloud
* Select the ground points from the aerial lidar as the 'Reference' cloud
* For the Distance Computation select the following parameters:

|General Parameter|set|
|-----------------|---|
|Octree|Auto|
|split X,Y and Z components|**X**|
|multi-threaded|# cores|

|Local modelling|set|
|---------------|---|
|local model|NONE|

After the computation is done, select the aligned cloud's "Active" scalar field to "C2C absolute distances (Z)" in the Properties window.

To convert into coordinate height Z instead of elevation (Edit->Scalar fields->Set SF as coordinate(s)). The resultant point cloud will be in units of height AGL. 

![](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/blob/master/img/kendall_grass_tls_agl.png)
 

* [Zhang W, Qi J, Wan P, Wang H, Xie D, Wang X, Yan G. An Easy-to-Use Airborne LiDAR Data Filtering Method Based on Cloth Simulation. Remote Sensing. 2016; 8(6):501](https://www.researchgate.net/profile/Wuming_Zhang2)
* CSF Website

## Multiscale Model to Model Cloud Comparison (M3C2)

M3C2 was developed by [Lague et al. (2013)](https://geosciences.univ-rennes1.fr/IMG/pdf/Accurate_3D_point_cloud_comparison_Lague_et_al-_revised_with_figures_feb2013.pdf)
for analyzing geomorphic change along river banks using terrestrial laser scanning. We analyzed both sfm and lidar point clouds using the [M3C2 plugin](http://www.cloudcompare.org/doc/wiki/index.php?title=M3C2_(plugin)) for CloudCompare.

M3C2 is ideal for our point cloud comparisons because it evaluates change in the horizontal, vertical, and orthogonal directions.

The cloud comparison tools use 'core' points which decimate point clouds to scales which are suitable for analyses. This is important with dense data like the TLS and sUAS sfm.

# CloudCompare Project .bin files

Each study area is saved as a binary (*\*.bin*) file with all of the available point clouds.

|Location|Types|# Point clouds|File size|Link|
|--------|-----|--------------|---------|----|
|Kendall Grassland|sUAS lidar, ALS, TLS, UAS SfM|6|1.7 Gb|[CyVerse DataStore](http://de.cyverse.org/dl/d/F7FFCD8F-04A3-4157-A7F4-B10B7D7A1581/kendall_frontiers_aoi_project1.bin)|
|Lucky Hills Shrubland|sUAS lidar, ALS, TLS, UAS SfM|5|2.7 Gb|[CyVerse DataStore](http://de.cyverse.org/dl/d/741A4C61-33F0-4F5E-B017-6F10F81F4ED6/luckyhills_frontiers_project_aoi1.bin)|
|Santa Rita Grazing|ALS, TLS, sUAS SfM|5|5 Gb|[CyVerse DataStore]()|

# M3C2

The Multiscale Model to Model Cloud Comparison (M3C2)([Lague et al. 2013](https://geosciences.univ-rennes1.fr/IMG/pdf/Accurate_3D_point_cloud_comparison_Lague_et_al-_revised_with_figures_feb2013.pdf)): 
* operates directly on point clouds without meshing or gridding.
* computes the local distance between two point clouds along the normal surface direction
* estimates for each distance measurement a confidence interval depending on point cloud roughness and registration error.

We use M3C2 to evaluate the absolute differences in the horizontal, vertical, and multiscale between point clouds in CloudCompare (v2.9.1).

### Outlier Removal

I created PDAL pipelines to remove vertical outliers and to establish 
height above ground (hag) for each of the point clouds.

PDAL uses .json files for executing pipelines.

[filters.mad](https://www.pdal.io/stages/filters.mad.html)

## Point Cloud Alignment

[CloudCompare Wiki Alignment and Registration](http://www.cloudcompare.org/doc/wiki/index.php?title=Alignment_and_Registration)

Point clouds projected in different datums and geoids can have 
significant misalignments (not necessarily errors). When I first load 
each point cloud into Cloud Compare I can see they do not line up exactly.

Are these misalignent 'measurement error'? Not really. 

For point clouds that were already projected, I used the Rotate/Translate axis alignment 
tool to move the clouds in the x,y, and z axis. If the point clouds have similar
point density and features, e.g. aerial lidar and sUAS eBee SfM, I use 
CloudCompare's fine registration with ICP.

I used the finely align two point cloud tool and "3-point picking" to align 
the SfM point clouds from the Firefly6 to the reference TLS scans from the Reigl.

In the case of the DJI Phantom 4 black and white targets were placed on the dGPS pins.

An easy way to align very large clouds is to create a clone of the data 
and then clip out a smaller transect. Using any of the above methods you align
the point cloud and then copy/paste the resultant transformation to clipboard.
You then click '[Edit > Apply Transformation](http://www.cloudcompare.org/doc/wiki/index.php?title=Apply_Transformation)' and 
paste the transform of the cloned transect.

Note: when working with exceptionally large point clouds (50-100 Gb in RAM) be sure to save often!.

## Projection and instrument uncertainty

The values provided below are mostly from the vendor reports which used known surfaces (e.g. runways) and ground control surveys to establish uncertainty. In the case of the sUAS Velodyne 32, [Sankey et. al. (2017)](http://onlinelibrary.wiley.com/doi/10.1002/rse2.44/full) reported the RMSE for the instrument over WGEW.

## PDAL reprojection

eBee projections were WGS84 in Latitude and Longitude, while the other datasets use UTM. To change I used a PDAL pipeline reproject.json:

```
$ docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/reprojection.json
$ sudo chown ${USER}:${USER} ebee_utm.las
```

```
{
  "pipeline":[
    {
      "filename":"/data/ebee_multispec_ultra_mild.las",
      "type":"readers.las",
      "spatialreference":"EPSG:4326"
    },
    {
      "type":"filters.reprojection",
      "in_srs":"EPSG:4326",
      "out_srs":"EPSG:32612"
    },
    {
      "type":"writers.las",
      "scale_x":"0.0001",
      "scale_y":"0.0001",
      "scale_z":"0.0001",
      "offset_x":"auto",
      "offset_y":"auto",
      "offset_z":"auto",
      "filename":"/data/ebee_utm.las"
    }
  ]
}
```

### Display in Entwine/Potree/Greyhound

After finishing the analyses I used Entwine to create web browser viewable data.

```
docker run -it -v ${PWD}:/data connormanning/entwine build -i /data/plot4_all_nadir_shutter_correction.las -o ~/entwine/plot4_all_nadir
```

```
docker run -it -v ~/entwine:/entwine -p 8080:8080 connormanning/greyhound
```


