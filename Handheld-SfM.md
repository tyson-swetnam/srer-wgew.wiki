# Handheld SfM

We collected imagery and video of terrestrial objects from both the Sony a6000 camera and DJI Osmo Zenmuse x3 and x5. 

We followed standard SfM collection procedures by moving the camara position between individual shots. For the video, images were extracted from the data stream at a rate which provided enough overlap for point cloud reconstruction. 

|Camera|Date|Object|
|------|----|------|
|a6000|6/28/2016|Mesquite|
|a6000|6/28/2016|Opuntia|
|a6000|7/22/2016|Bunch Grasses|

### UA-C Transects

|Camera|Date|Object|
|------|----|------|
|DJI Osmo x3|8/17/2016|Plot 4 Start Pin|
|DJI Osmo x3|8/17/2016|Plot 4 Transect 1|
|DJI Osmo x3|9/28/2016|Plot 4 Transect 1|
|DJI Osmo x3|9/28/2016|Plot 4 Transect 1|

# DJI Osmo videos 

Concurrent to the DJI Phantom 3/4 flights I walked along each transect of the study area taking 4k videos using a gimbal stabilized DJI Osmo.

The Osmo was held overhead approximately nadir and at 4 oblique angles, roughly 25 degrees down and 45 degrees off the path of travel facing in toward the transect. 

The elevation of the Osmo was ~ 2.5 - 3.5 meters above ground level.

## Video decomposition

I used [`ffmpeg`](https://ffmpeg.org/) to convert the .mp4 and .avi files to JPEG images

```
ffmpeg -i myvideo.avi -qscale:v 2 -vf fps=3 img%03d.jpg
```

where `fps=3` creates an image rate of 3 frames a second (we shot our 4k video at 24 and 30 fps).

We do not need to extract all 24 frames per second of film. The rate of frame extraction should be consistent with an 80%-85% overlap between neighboring images to ensure successful alignment of images in the sfm program.  

I use `%03d` to add the number of images, here I am trying to keep my images under 1,000 per video.

`-qscale:v 2` renders the highest quality `.jpg`

## Editing exported .jpg EXIF 

I want to add the camera information from the DJI Osmo X3 or X5, and Sony a6000 back into the exported .jpgs created by FFmpeg.

One option is to use [ExifTool](https://www.sno.phy.queensu.ca/~phil/exiftool/)by Phil Harvey.

 
