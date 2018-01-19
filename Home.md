![](https://pods.iplantcollaborative.org/wiki/download/attachments/21139012/20151008_121521.jpg)
# Background

This repository contains quickstart tutorials, links to data and metadata, and object oriented code used in [Swetnam et al. (2018)](https://www.frontiersin.org/articles/10.3389/fpls.2017.02144/full) in Frontiers in Plant Science: Optical approaches to remote sensing special issue.

The objective of this wiki is to demonstrate by short tutorials and examples how to collect 3D remotely sensed data for dryland ecosystems from both sUAS, terrestrial (hand-held and tripod), and manned aircraft lidar and SfM, and how to fuse those data together to create usable data.

Expected benefits of these data include high resolution, high temporal frequency monitoring of terrestrial ecosystems, and methods for cross-scale fusion to lower spatial resolution data with broader spatial extents, e.g. the [NEON Airborne Observation Platform (AOP)](http://www.neonscience.org/data-collection/airborne-remote-sensing) manned aircraft lidar, hyperspectral, and rgb camera data.

# Hardware
[![Sensors](https://github.com/tyson-swetnam/srer-wgew/blob/master/img/sensors.jpg)](https://www.lucidchart.com/documents/view/8059f589-cb09-4e19-9958-f9e404b4c635/0 "Sensors")

## Small Unmanned Aerial Systems (sUAS)

### eBee and ServiceDrone Octocopter
[![WGEW sUAS](https://i.ytimg.com/vi/YpNIWaFXQs4/maxresdefault.jpg)](https://www.youtube.com/watch?v=YpNIWaFXQs4
 "eBee and Octocopter")

### DJI Phantom 4
[![Phantom 4 sUAS SfM](https://i.ytimg.com/vi/IklFgsnGG0c/maxresdefault.jpg)](https://www.youtube.com/watch?v=IklFgsnGG0c "Phantom 4 sUAS SfM")

### BirdsEyeView Firefly6
[![Firefly6 sUAS](https://i.ytimg.com/vi/xgNtQymN5GQ/maxresdefault.jpg)](https://youtu.be/xgNtQymN5GQ "Firefly6 sUAS")

#### SfM First attempt
[![Firefly6 sUAS SfM 1](https://i.ytimg.com/vi/c1_yFK5jYC8/maxresdefault.jpg)](https://youtu.be/c1_yFK5jYC8 "Firefly6 sUAS SfM 1")
#### SfM First attempt tighter zoom
[![Firefly6 sUAS SfM 2](https://i.ytimg.com/vi/c1_yFK5jYC8/maxresdefault.jpg)](https://youtu.be/1aK9BHkO3TA "Firefly6 sUAS SfM 2")

## Handheld Cameras
[![DJI Osmo](https://i.ytimg.com/vi/GYWDRolTg2A/maxresdefault.jpg)](https://youtu.be/GYWDRolTg2A "DJI Osmo")

## Desktop Workstations

We used an Intel dual core XEON E5 v3 2630 Supermicro Motherboard Full Tower workstation with 256GB RAM and two NVIDIA 1080GTX GPUs running Microsoft Windows 10. We also used an Intel i7 6900k micro ATX cube with 128 GB RAM and two NVIDIA 1080GTX GPUs running Ubuntu 16.04.

##### XEON Tower

<img src="https://pods.iplantcollaborative.org/wiki/download/attachments/21135886/20151113_105730.jpg" width="400"><img src="https://pods.iplantcollaborative.org/wiki/download/attachments/21135886/20151028_152754.jpg" width="400">

##### i7 Cube

<img src="https://pods.iplantcollaborative.org/wiki/download/attachments/29001183/20161006_092233.jpg" width="400"><img src="https://pods.iplantcollaborative.org/wiki/download/attachments/29001183/20161006_092223.jpg" width="400">

## Atmosphere Cloud

CyVerse [Atmosphere](http://atmo.cyverse.org) has numerous featured images and variable sized instances for launching virtual machines.

Follow our [EZ installation of popular data science workbench tools](https://cyverse-ez-quickstart.readthedocs-hosted.com/en/latest/) from [CyVerse Learning Center](http://learning.cyverse.org/en/latest/).

## Jetstream Cloud

[<img src="https://www.tacc.utexas.edu/image/journal/article?img_id=1337469&t=1469547832564" width="400">](https://jetstream-cloud.org/)

Similar to CyVerse Atmosphere, the [NSF XSEDE](https://portal.xsede.org/my-xsede#/guest) Jetstream Cloud was used to produce and analyze point clouds. 

[Jetstream Quickstart](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/tree/master/jetstream)

For Jetstream different [base images](https://use.jetstream-cloud.org/application/images/54) and [custom images](https://use.jetstream-cloud.org/application/images/330) using a combination of Docker containers and stand alone software compiled from source were used.

For analysis software built in [Docker](https://www.docker.com/), I installed Docker CE on the base `Ubuntu 14.04 Development` image provided by Jetstream, [image here](https://use.jetstream-cloud.org/application/images/359). New instances can be launched using the `docker pull` command in a terminal.

We used [iRODS iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Setting+Up+iCommands) to move our data from our local machines onto the CyVerse Data Store, and then onto the Jetstream VMs. We also used [Drive](https://github.com/odeke-em/drive) a command line interface for `drive.google.com` to move archived imagery data from the sUAS onto the CyVerse DataStore and VMs. 

## [University of Arizona HPC](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/tree/master/uahpc)

The University of Arizona's High Performance Computer with GPU, called *El Gato*, was used to run structure from motion modelling in [Agisoft Photoscan](http://www.agisoft.com/) in a distributed interface (master + worker nodes). 

# Software

## Docker containers

|Software|Version|Date|
|--------|-------|----|
|[PDAL](https://www.pdal.io/)|1.5||
|[Entwine](https://entwine.io/)|1.0||
|[QGIS](https://github.com/kartoza/docker-qgis-desktop)|2.14 LTR||

## [CloudCompare](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/tree/master/cloudcompare)

[CloudCompare quickstart](https://github.com/tyson-swetnam/lidar_sfm_data_fusion/tree/master/cloudcompare)

We installed [CloudCompare](http://www.danielgm.net/cc/) Version 2.9.1 using [Snap](https://snapcraft.io/docs/core/install)

## OSGEO

The custom Jetstream image uses GDAL 2.1 and GRASS 7.2 built from [source](https://grasswiki.osgeo.org/wiki/Compile_and_Install).

*QGIS was run using the Docker container from [Kartoza](https://github.com/kartoza/docker-qgis-desktop)*

## Open Drone Map

We cloned the [Web Open Drone Map](https://github.com/OpenDroneMap/WebODM) from its Github repository. 

## Agisoft

[Photoscan Pro](http://www.agisoft.com/) (Version 1.3) can be downloaded directly from the Agisoft. A licence must be purchased to use on every node.
