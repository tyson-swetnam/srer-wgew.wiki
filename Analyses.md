## Point Cloud Density 

We calculated point cloud densities within the study area AOIs with CloudCompare and PDAL. For the terrestrial lidar we calculated these values in the area immediately around the scan locations; for areas further away the point density drops off toward zero.

* Load the point cloud
* Select Tools > Other > Density

|Parameter|Selection|
|---------|---------|
|Method|Precise|
|radius|0.5642|
|Output|Surface Density|

The `radius = 0.5642` calculates point density equivalent to 1 m<sup>2</sup>. 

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
|Terestrial lidar|Kendall, Santa Rita|Kendall, Lucky Hills|Kendall, Lucky Hills, Santa Rita|Kendall, Lucky Hills|Santa Rita|Santa Rita| Santa Rita|
|sUAS lidar|||Kendall, Lucky Hills|Kendall, Lucky Hills|
|Aerial manned lidar||||Kendall, Lucky Hills|Santa Rita|Santa Rita|Santa Rita|


In the following tables we present results from the Reigl VZ-400 to (1) itself if there were at least two scans at the site over consecutive dates (as was the case in Kendall Grassland and Santa Rita UA-C), demonstrating model-to-model reproducability; (2) the ServiceDrone Velodyne lidar at WGEW; (3) the manned aerial lidar (Woolpert and Sanborn) at both WGEW and SRER; (4) the eBee SFM at WGEW; (5) DJI Phantom 4 SfM, (6) FireFLY6 SfM, and (7) DJI Osmo SfM at SRER.

These RMSE<sub>z</sub> values represent vertical differences  final estimates of difference after fine alignment of the clouds. The WGEW Woolpert manned aerial lidar, sUAS lidar, and eBee SfM point clouds all required 3-point picking and fine alignment to match with the terrestrial lidar prior to calculating height distances and M3C2. The SRER Sanborn manned lidar aligned well with the terrestrial lidar, and the Phantom 4 SfM used the same GCPs as the terrestrial lidar. The FireFLY6 SfM and DJI Osmo Zenmuse SfM both used 3-point picking and fine alignment with scale changes to align to the aerial lidar, terrestrial lidar, or Phantom 4 SfM.

### Bare Earth

#### Height (z), Horizontal (xy), and M3C2 distance
|Kendall Grassland|RMSE<sub>z</sub> m|RMSE<sub>h</sub> m|M3C2 distance|
|-----------------|------------------|------------------|-------------|
|TLS|0.01&plusmn;0.02|0.01&plusmn;0.02|0.01&plusmn;0.02| 
|sUAS lidar|0.05&plusmn;0.1|0.35&plusmn;0.5|0.03&plusmn;0.15|
|sUAS eBee SfM|0.05&plusmn;1.51|0.08&plusmn;0.1|0.35|
|Woolpert lidar|-0.06&plusmn;0.1|0.13&plusmn;0.1|0.02&plusmn;0.05|

|Lucky Hills Shrubland|RMSE<sub>z</sub> m|RMSE<sub>h</sub> m|M3C2 distance|
|---------------------|------------------|------------------|-------------|
|sUAS lidar|0.01&plusmn;0.02|0.01&plusmn;0.02|0.01&plusmn;0.02|
|sUAS eBee SfM|&plusmn;?|&plusmn;?| |
|Woolpert lidar|&plusmn;?|&plusmn;?| |

|Santa Rita Woodland|RMSE<sub>z</sub> m|RMSE<sub>h</sub> m|M3C2 distance|
|-------------------|------------------|------------------|-------------|
|TLS|0.01&plusmn;0.02|0.01&plusmn;0.02|0.01&plusmn;0.02|
|sUAS Firefly6 SfM|0.01&plusmn;0.04|0.03&plusmn;0.03|0.01&plusmn;0.04|
|sUAS Phantom 4 SfM|0.1&plusmn;0.02|0.05&plusmn;0.05|0.88&plusmn;0.1|
|Osmo SfM|0.05&plusmn;0.12|0.22&plusmn;0.14|0.15&plusmn;0.13|
|Sanborn lidar|0.08&plusmn;0.1|0.13&plusmn;0.25|0.10&plusmn;0.13|

### Herbaceous (grasses)
#### M3C2 Riegl terrestrial lidar vs SfM

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-----------------|----------------|----------------|-------------|
|TLS|0.05&plusmn;0.10|0.03&plusmn;0.04|0.02&plusmn;0.10|
|sUAS lidar|0.36&plusmn;0.33|0.23&plusmn;0.31|0.03&plusmn;0.41|
|sUAS eBee SfM|-0.25&plusmn;0.50|-0.23&plusmn;0.34|
|Woolpert lidar|-0.44&plusmn;0.60|NA|-0.34&plusmn;0.45|

There was little change in the grass cover between the first and second scans at Kendall. The most significant changes are from differences in point density around the TLS units. The sUAS lidar picked up the grasses, based on its vertical distribution of point heights, but was not dense enough to resolve individual bunch grasses. The sUAS eBee SfM had too low of resolution to pick up on continuous structure in the grass. The final model for the eBee suggests that the surface of the point cloud is somewhere in the intermediate height of the actuall grass, relative to its height registered along areas of bare ground. 

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-------------------|----------------|----------------|-------------|
|TLS|-0.06&plusmn;0.08|0.04&plusmn;0.02|-0.05&plusmn;0.15|
|Phantom 4 SfM|-0.06&plusmn;0.08|-0.06&plusmn;0.08|-0.06&plusmn;0.08|
|DJI Osmo Zenmuse x3|-0.05&plusmn;0.36|0.2&plusmn;0.15|

Between the first and second lidar scans there is little change in the vertical cover of grass on the plot. One problem with the terrestrial lidar is that between scans the grasses are waving in the wind, causing multiple hits for tall seed heads (panicles). The Osmo models do not pick up the fine grasses in the SRER transect; however, they do pick up the rugose surface features including cobbles and large rocks.

The SRER Sanborn lidar does not register fine herbaceous grasses (nor was it measured during the same period of time, so a comparison cannot be made).

### Shrubs and cacti (<2 m)

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-----------------|----------------|----------------|-------------|
|TLS|-0.13&plusmn;0.50|0.20&plusmn;0.22| |
|sUAS lidar|&plusmn;?|&plusmn;?|-0.65 0&plusmn;1.10|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Lucky Hills Shrubland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|---------------------|----------------|----------------|-------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-------------------|----------------|----------------|-------------|
|TLS|-0.03&plusmn;0.03|0.06&plusmn;0.03|-0.05&plusmn;0.15|
|sUAS Firefly6 SfM|-0.22&plusmn;0.3|0.32&plusmn;0.33|
|sUAS Phantom 4 SfM|-0.13&plusmn;0.6|0.05&plusmn;0.07|
|Osmo SfM|-0.1&plusmn;0.13|0.2&plusmn;0.15|
|Sanborn lidar|-1.3&plusmn;1.6|0.14&plusmn;0.10|

### Tall woody shrubs and cacti (>2 m)

|Kendall Grassland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-----------------|----------------|----------------|-------------|
|TLS|&plusmn;?|&plusmn;?|-0.05&plusmn;0.15|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|-0.21&plusmn;0.4|0.55&plusmn;0.34|

|Lucky Hills Shrubland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|---------------------|----------------|----------------|-------------|
|TLS|&plusmn;?|&plusmn;?|
|sUAS lidar|&plusmn;?|&plusmn;?|
|sUAS eBee SfM|&plusmn;?|&plusmn;?|
|Woolpert lidar|&plusmn;?|&plusmn;?|

|Santa Rita Woodland|RMSE<sub>z</sub>|RMSE<sub>h</sub>|M3C2 distance|
|-------------------|----------------|----------------|-------------|
|TLS|0.01&plusmn;0.02|0.01&plusmn;0.02|0.01&plusmn;0.02|
|sUAS Firefly6 SfM|-0.25&plusmn;0.32|0.41&plusmn;0.41|
|sUAS Phantom 4 SfM|-0.3&plusmn;0.6|-0.03&plusmn;0.05|-0.03&plusmn;0.05|
|Sanborn lidar|-0.25&plusmn;0.15|0.1&plusmn;0.25| 

The DJI Osmo Zenmuse x3/x5 was not used for measuring tall trees in the UA-C transect
The Osmo was used to generate local scale models of the grazing transects used in [Gillan et al. (2017)](http://www.tucson.ars.ag.gov/rise/Posters/GillanPoster.pdf)