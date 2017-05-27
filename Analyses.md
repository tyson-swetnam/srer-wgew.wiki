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

* Open the cloud-to-cloud distance tool (Tools > Distance > Cloud/Cloud or Cloud/Mesh)
* Select the 'Compared' cloud as the terrestrial lidar or SfM point cloud
* Select the ground points from the aerial lidar as the 'Reference' Cloud or Mesh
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

# Multiscale Model to Model Cloud Comparison (M3C2)

We use Multiscale Model to Model Cloud Comparison (M3C2)([Lague et al. 2013](https://geosciences.univ-rennes1.fr/IMG/pdf/Accurate_3D_point_cloud_comparison_Lague_et_al-_revised_with_figures_feb2013.pdf)). M3C2 was developed by Lague et al. (2013) for analyzing geomorphic change along river banks using terrestrial laser scanning. [M3C2 plugin](http://www.cloudcompare.org/doc/wiki/index.php?title=M3C2_(plugin)) for CloudCompare (v2.9.1) is ideal for our point cloud comparisons because it evaluates change in the horizontal, vertical, and orthogonal directions. 

The comparison tools use 'core' points which decimate point clouds to scales which are suitable for analyses. This is important with variable density data like the TLS and extremely dense data, like the sUAS and hand held SfM.

Other benefits of the M3C2:

* operates directly on point clouds without meshing or gridding,
* computes the local distance between two point clouds along the normal surface direction,
* estimates for each distance measurement a confidence interval depending on point cloud roughness and registration error.

For our M3C2 analyses of height difference (dz) we set the terrestrial lidar cloud as the 'reference' (Cloud #1). We subsampled the terrestrial lidar cloud to the same scale for each test cloud. We assumed that the registration error between the two lidar clouds was ~2 cm.

Scalars for the Kendall Grassland September vs October scans:

|M3C2 Main Parameters|Scalars|Scalars|
|--------------------|-------|-------|
|Normals|diameter = 0.457268|
|Projection|diameter = 0.457268|diameter = 0.457268|
|Core Points|subsample cloud #1| 0.10000|
|Registration error| 0.02|

|M3C2 Normals|Scalars|Scalars|
|------------|-------|-------|
|Calculation mode|Vertical|use core points|
|Preferred orientation|+Z||

|M3C2 Advanced|Scalars|
|------------|-------|
|defaults||

|M3C2 Output|Scalars|
|------------|-------|
|defaults | |

# Cross comparisons of point cloud accuracy

In the case of the aerial lidar vs terrestrial lidar, I used the lower density cloud as the 'normals' layer. The scale parameters were 'guessed' by the M3C2 module based on the sample.

In this section I compare the differences in measured values of different types of sensing to other point clouds.

| |Terestrial lidar|sUAS lidar|Aerial manned lidar|eBee SfM|Phantom 4 SfM|FireFLY6 SfM|DJI Osmo SfM|
|-|----------------|----------|-------------------|--------|-------------|------------|------------|
|Terestrial lidar|Kendall, Santa Rita|
|sUAS lidar|
|Aerial manned lidar|
|eBee SfM|
|Phantom 4 SfM|
|FireFLY6 SfM|
|DJI Osmo SfM| 

### Bare Earth

In the following tables I present the results from comparing a terrestrial lidar scan from the Reigl VZ-400 to (1) itself if there were two scans at the site over consecutive dates (as was the case in Kendall Grassland and Santa Rita UA-C), (2) ServiceDrone Velodyne lidar, (3) the manned aerial lidar (Woolpert and Sanborn), (4) the eBee SFM, (5) DJI Phantom 4 SfM, (6) FireFLY6 SfM, and (7) DJI Osmo SfM.

Terrestrial lidar vs 

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-----------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Lucky Hills Shrubland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|---------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS Firefly6 SfM|&plusmn;?|&plusmn;?|
|sUAS Phantom 4 SfM|&plusmn;?|&plusmn;?|
|Osmo SfM|&plusmn;?|&plusmn;?|
|Sanborn lidar|&plusmn;?|&plusmn;?|

### Herbaceous (grasses)

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-----------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Sanborn lidar|&plusmn;?|&plusmn;?|

### Short (<2 m) Woody shrubs

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-----------------|----------------|----------------|-------------|
|TLS|&plusmn;?|&plusmn;?| |
|sUAS lidar|&plusmn;?|&plusmn;?|-0.65 0&plusmn;1.1|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Lucky Hills Shrubland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|---------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS Firefly6 SfM|&plusmn;?|&plusmn;?|
|sUAS Phantom 4 SfM|&plusmn;?|&plusmn;?|
|Osmo SfM|&plusmn;?|&plusmn;?|
|Sanborn lidar|&plusmn;?|&plusmn;?|

### Tall (>2 m) woody shrubs

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-----------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Lucky Hills Shrubland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|---------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|
|-------------------|----------------|----------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS Firefly6 SfM|&plusmn;?|&plusmn;?|
|sUAS Phantom 4 SfM|&plusmn;?|&plusmn;?|
|Osmo SfM|&plusmn;?|&plusmn;?|
|Sanborn lidar|&plusmn;?|&plusmn;?| 