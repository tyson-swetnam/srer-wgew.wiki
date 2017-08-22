# Rational

The century old [Santa Rita Experimental Range (SRER)](https://cals.arizona.edu/srer/) [Est. 1902] is now a National Ecological Observatory Network (NEON) [Core site](http://www.neonscience.org/field-sites/field-sites-map/SRER) with an anticipated program period of up to 30 years. 

Data will be collected continously by NEON at monitoring locations across the SRER, and annual overflights will be conducted by the [Airborne Observatory Platform (AOP)](http://www.neonscience.org/data-collection/airborne-remote-sensing). The AOP collects (1) USGS [QL1 8-12 points per meter square (ppsm)](https://pubs.usgs.gov/tm/11b4/pdf/tm11-B4.pdf)] lidar, (2) Red-Green-Blue (RGB) photogrammetry with 25 cm ground sample distance [GSD], and (3) hyperspectral data cubes measuring reflected light energy in 428 narrow spectral bands extending from 380 to 2510 nm with a spectral sampling of five nm and a 1 meter GSD. The AOP data will be collected across the entire SRER (~21,000 Ha).

The data in this study are at a much lower spatial resolution, but have the potential to be collected at much higher temporal resolution. For example, sUAS could be flown over the fetch footprints of each of the several eddy covariance flux towers ([Creosote](https://fluxnet.ornl.gov/site/2754), [Grassland](https://fluxnet.ornl.gov/site/4271), [Mesquite](https://fluxnet.ornl.gov/site/1055)) operating on the SRER, or the NEON monitoring plots, at up to daily resolution. The availability of these data would complement the ongoing NEON effort by providing phenological information and structural change detection at two to three orders of magnitude higher detail than the AOP RGB or lidar. 

## Leveraging XSEDE Resources

CyVerse Atmosphere and XSEDE Jetstream virtual machines which are useful for working with NEON and these sUAS data in several ways:

1. By hosting these very large datasets on a cyberinfrastructure, like the CyVerse [DataStore](http://www.cyverse.org/data-store) and [DataCommons](http://datacommons.cyverse.org/), the data can be moved quickly on to VMs using [iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands) or [FUSE](https://pods.iplantcollaborative.org/wiki/display/DS/Using+FUSE+to+Mount+the+CyVerse+Data+Store) without having to come over a LAN and local ISP which may be much much slower.

2. Analyses can be scripted in `.sh`, `.ipynb` and `.py`, or `.R` and `.Rmd` which leverage Project Jupyter or R and RStudio running on the VM.

3. Opensource software like [web-OpenDroneMap](https://github.com/OpenDroneMap/WebODM) can be pre-started on one or multiple VMs (master + workers), allowing users to remotely upload data directly and run multiple jobs at one time.

## Leveraging Google and Amazon

The same tools hosted (for free) by CyVerse and XSEDE can be purchased or used under academic campus licensed agreements.

Users can upload their data to S3 or Google's Drive platform, and connect these to Jetstream, Atmosphere, or Amazon AWS / Microsoft Azure cloud services running similar Linux configuration VMs.

Google Drive can be [FUSE](https://github.com/astrada/google-drive-ocamlfuse) mounted, or use a large file transfer protocol like [odeke-em/drive](https://github.com/odeke-em/drive).