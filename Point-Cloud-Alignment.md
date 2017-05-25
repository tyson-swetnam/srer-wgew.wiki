For easier point cloud viewing and editing a GPU video card is strongly encouraged.

The point cloud data were initially in different [datums and projections](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/wiki/sfm#suas-sfm), depending on the vendor and delivery specification.
 
When these data are loaded for the first time together in CloudCompare the differences in their horizontal and vertical positions are obvious. To align datasets that are rotationally offset we used the interactive [Rotation/Translation tool](http://www.cloudcompare.org/doc/wiki/index.php?title=Interactive_Transformation_Tool).

We did not modify the scale of the point clouds  from the TLS, ALS, or sUAS SfM w/ GPS.
We did modify the scale of sUAS and handheld SfM generated from the a6000 and DJI Osmos, which did not have geo-location data from the field tagged to the image EXIFs.

For all of our analyses we use ground control points when available. When GCPs were not available, 
we used the TLS point cloud as a first order reference in CloudCompare using [3-point picking](http://www.cloudcompare.org/doc/wiki/index.php?title=Point_picking) and then [Fine alignment](http://www.cloudcompare.org/doc/wiki/index.php?title=ICP).

# CloudCompare Project .bin files

Each study area is saved as a binary (*\*.bin*) file with all of the available point clouds.

|Location|Types|# Point clouds|File size|Link|
|--------|-----|--------------|---------|----|
|Kendall Grassland|sUAS lidar, ALS, TLS, UAS SfM|6|1.7 Gb|[CyVerse DataStore](http://de.cyverse.org/dl/d/F7FFCD8F-04A3-4157-A7F4-B10B7D7A1581/kendall_frontiers_aoi_project1.bin)|
|Lucky Hills Shrubland|sUAS lidar, ALS, TLS, UAS SfM|5|2.7 Gb|[CyVerse DataStore](http://de.cyverse.org/dl/d/741A4C61-33F0-4F5E-B017-6F10F81F4ED6/luckyhills_frontiers_project_aoi1.bin)|
|Santa Rita Grazing|ALS, TLS, sUAS SfM|5|5 Gb|[CyVerse DataStore]()|

## Point Cloud Alignment

[CloudCompare Wiki Alignment and Registration](http://www.cloudcompare.org/doc/wiki/index.php?title=Alignment_and_Registration)

Point clouds projected in different datums and geoids can have 
significant misalignment. When I first load 
each point cloud into CloudCompare I can see they do not line up exactly.

Are these misalignments 'measurement errors'? Not really. 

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
