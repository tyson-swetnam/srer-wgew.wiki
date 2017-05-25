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
## Outlier Removal

I created PDAL pipelines to remove vertical outliers and to establish 
height above ground (hag) for each of the point clouds.

PDAL uses .json files for executing pipelines.

[filters.mad](https://www.pdal.io/stages/filters.mad.html)

## Display in Entwine/Potree/Greyhound

After finishing the analyses I used Entwine to create web browser viewable data.

```
docker run -it -v ${PWD}:/data connormanning/entwine build -i /data/plot4_all_nadir_shutter_correction.las -o ~/entwine/plot4_all_nadir
```

```
docker run -it -v ~/entwine:/entwine -p 8080:8080 connormanning/greyhound
```