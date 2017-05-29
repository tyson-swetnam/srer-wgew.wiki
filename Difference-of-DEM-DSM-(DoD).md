# DEM / DSM Creation

In CloudCompare I loaded the point clouds and selected the Tools > Projection > Rasterize (and contour plot).

I used the following parameters to generate the initial DEM / DSMs:

|Grid|scalar
|----|------|
|Step size|0.5 m|
|active layer| Height grid values|

|Projection|DEM<sub>1</sub>|DSM<sub>2</sub>
|----------|------|-------|
|direction|Z|Z|
|cell height|minimum height|maximum height|
|interpolate SF|minimum value|maximum value|

|Empty cells|scalar|
|-----------|------|
|Fill cells|leave empty|

|Export|scalar|
|------|------|
|Options|raster height|
|Raster|geotiff|

# Raster Calculations

In QGIS I used the default Raster Calculator to create two types of DEM/DSM of Difference: (1) a minimum elevation DoD<sub>1</sub>, and (2) a maximum elevation DoD<sub>2</sub>

* The first two DoD<sub>1</sub> use the estimated DEM (min height) for the manned aerial lidar and eBee sfm minus the terrestrial lidar minimum height:

  * DoD<sub>1</sub> = DEM<sub>als</sub> - DEM<sub>tls</sub>

  * DoD<sub>1</sub> = DEM<sub>ebee</sub> - DEM<sub>tls</sub>  

* The second DoD<sub>1</sub> compares the eBee DEM to the manned aerial lidar DEM:

   * DoD<sub>1</sub> = DEM<sub>ebee</sub> - DEM<sub>als</sub> 

* The next DoD<sub>2</sub> use the estimated DSM (max height) for the manned aerial lidar and eBee sfm maximum heights minus the terrestrial lidar maximum height.

   * DoD<sub>2</sub> = DSM<sub>als</sub> - DSM<sub>tls</sub>

   * DoD<sub>2</sub> = DSM<sub>ebee</sub> - DSM<sub>tls</sub>  

* The last DoD<sub>2</sub> compares the eBee DSM to the manned aerial lidar DSM:

   * DoD<sub>1</sub> = DSM<sub>ebee</sub> - DSM<sub>als</sub> 
