# Background

The century old [Santa Rita Experimental Range (SRER)](https://cals.arizona.edu/srer/) [Est. 1902] is now a National Ecological Observatory Network (NEON) [Core site](http://www.neonscience.org/field-sites/field-sites-map/SRER) with an anticipated program period of up to 30 years. 

Data will be collected continously by NEON at monitoring locations across the SRER, and annual overflights will be conducted by the [Airborne Observatory Platform (AOP)](http://www.neonscience.org/data-collection/airborne-remote-sensing). The AOP collects (1) USGS [QL1 8-12 points per meter square (ppsm)](https://pubs.usgs.gov/tm/11b4/pdf/tm11-B4.pdf)] lidar, (2) Red-Green-Blue (RGB) photogrammetry with 25 cm ground sample distance [GSD], and (3) hyperspectral data cubes measuring reflected light energy in 428 narrow spectral bands extending from 380 to 2510 nm with a spectral sampling of five nm and a 1 meter GSD. The AOP data will be collected across the entire SRER (~21,000 Ha).

The data in this study are at a much lower spatial resolution, but have the potential to be collected at much higher temporal resolution. For example, sUAS flown over the fetch footprints of each of the several eddy covariance flux towers ([Creosote](https://fluxnet.ornl.gov/site/2754), [Grassland](https://fluxnet.ornl.gov/site/4271), [Mesquite](https://fluxnet.ornl.gov/site/1055)) operating on the SRER, or the NEON monitoring plots,  could be collected at up to daily resolution. The availability of such data would complement the ongoing NEON effort by providing phenological information and structural change detection at two to three orders of magnitude higher detail than the AOP RGB or lidar. 

## Leveraging XSEDE Resources

CyVerse Atmosphere and XSEDE Jetstream virtual machines are useful for working with NEON and these sUAS data in several unique ways:

1. Hosting very large datasets on cyberinfrastructure, like [NEON](http://data.neonscience.org/home), [OpenTopography.org](http://opentopo.sdsc.edu/datasets), the CyVerse [DataStore](http://www.cyverse.org/data-store) and [DataCommons](http://datacommons.cyverse.org/), data can be moved quickly onto Jetstream and Atmosphere VMs using [iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands) or [FUSE](https://pods.iplantcollaborative.org/wiki/display/DS/Using+FUSE+to+Mount+the+CyVerse+Data+Store), or `wget` and `curl`, without having to come over a LAN and local ISP which may be much much slower depending on the user's location.

2. Analyses can be scripted in `.sh`, `.ipynb` and `.py`, or `.R` and `.Rmd` which leverage open source GIS (GRASS/GDAL/QGIS), Project Jupyter, or R and RStudio running on the VM. The analysis scripts can be hosted by CyVerse or Github and similarly be copied to the VM by `git clone` or `wget` commands.

3. OpenSource software like [web-OpenDroneMap](https://github.com/OpenDroneMap/WebODM) can be run on one or multiple VMs (master + workers), allowing users to remotely upload data directly and run multiple jobs at one time.

4. Analysis of sUAS and NEON data with [DataCarpentry techniques](http://www.datacarpentry.org/) in RStudio and Jupyter are one example of augmenting NEON data with high resolution 3rd party data. For example, a Jetstream user could spin up a new VM, [install all of the necessary GIS dependencies and r-packages](https://github.com/tyson-swetnam/atmo_install_scripts), and then use NEON's [Data API](http://data.neonscience.org/data-api) to move data from a specific location at a specific range of dates onto the VM. They could then load their own data onto the VM using CyVerse or some other cloud storage service. Once their analyses are complete, they would move their data onto CyVerse DataCommons or OpenTopography.org's [User Contributed Data](http://www.opentopography.org/about/data_hosting).

## Leveraging Google and Amazon

Commercial data storage and analysis platforms besides the ones hosted by CyVerse and XSEDE, can also be purchased, or used under academic campus licensing agreements.

Users can also choose to upload their data to [S3](https://aws.amazon.com/s3) or [Google's Drive](https://edu.google.com/products/productivity-tools/) platform, and connect these to Jetstream, Atmosphere, [Amazon AWS](https://aws.amazon.com/education/) / [Microsoft Azure](https://azure.microsoft.com/en-us/community/education/) cloud services running similar Linux configuration VMs.

Google Drive can be [FUSE](https://github.com/astrada/google-drive-ocamlfuse) mounted, or use a large file transfer protocol like [odeke-em/drive](https://github.com/odeke-em/drive) to move data onto the VMs.