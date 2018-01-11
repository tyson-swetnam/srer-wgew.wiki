# Moving lidar data from CyVerse to Virtual Machines

My data are housed on the CyVerse DataStore. Collections can be fairly large (500 Gb to 1.5 Tb). To move the data I [use iRODS and iCommands](https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands) from the DataStore onto a Jetstream XXL VM running [Ubuntu 16.04 with Docker CE](https://use.jetstream-cloud.org/application/images/107).

```
cd /vol_d/
mkdir lidar
cd lidar
iget -KPQbrv /iplant/home/shared/srer-wgew/data/srer/lidar_2011
```

These particular lidar data are in sub-folders based on their Township & Range Section IDs. To move them into a single directory, so I used:

```
find /vol_d/lidar/2015/ -name '*.las' -exec mv {} /vol_d/lidar/2015/ \;
```

Once the data are moved, I can take a look at them using [LAStools via Docker](https://github.com/Pointscene/docker-lastools):

```
ls
docker pull pointscene/lastools
docker run -v /${PWD}:/data pointscene/docker-lastools lasinfo /data/<filename>.las
```


## Outlier Removal

[PDAL's statistical outlier](https://www.pdal.io/stages/filters.outlier.html) tool removes points that are far above the ground. I loop through the lidar file directory, targeting the individual .las/.laz files and use PDAL's pipeline to filter them:

```
ls *.las | cut -d. -f1 | xargs -P40 -I{} \
sudo docker run \
-v ${HOME}:/home \
-v /vol_d:/vol_d \
-v ${PWD}:/data \
pdal/pdal:1.5 pdal \
pipeline /home/pdal_jsons/outlier.json \
--readers.las.filename=/data/{}.las \
--writers.las.filename=/vol_d/lidar/2015/{}.las
```

The `outlier.json` script looks like:

```
{
  "pipeline":[
    "/data/{}.las",
    {
      "type":"filters.outlier",
      "method":"statistical",
      "mean_k":12,
      "multiplier":2.2
    },
    {
      "type":"filters.range",
      "limits":"Classification![7:7]"
    },
    {
      "type":"writers.las",
      "filename":"/vol_d/lidar/{}.las"
    }
  ]
}
```

## Tile reprojection

PDAL pipeline with `gdal.json` and `reproject.json` to change the projection of the original data to a format that can be read by Greyhound (Entwine, Potree, Cesium):

```
$ docker run -v ${PWD}:/data pdal/pdal:1.5 pdal pipeline /data/gdal.json
$ sudo chown ${USER}:${USER} ebee_utm.las
```

I used [PDAL's filter.reprojection](https://www.pdal.io/stages/filters.reprojection.html) to change the projection from the original [Arizona Central State Plane EPSG:2223](http://spatialreference.org/ref/epsg/2223/) to [WebMercator WGS84 EPSG:3857](http://spatialreference.org/ref/sr-org/7483/), and then created digital surface models using the writers.gdal option

```
{
    "pipeline": [
        {
            "type":"readers.las",
            "spatialreference":"EPSG:2223"
        },
        {
            "type":"filters.reprojection",
            "in_srs":"EPSG:2223",
            "out_srs":"EPSG:3857"
        },
        {
            "type":"writers.las",
            "scale_x":"0.000001",
            "scale_y":"0.000001",
            "scale_z":"0.01",
            "offset_x":"auto",
      	    "offset_y":"auto",
	    "offset_z":"auto"
        },
        {
            "filename":"/vol_d/lidar/2015/gtiffs/{}",
            "gdaldriver":"GTiff",
            "output_type":"all",
            "resolution":1.0,
            "type": "writers.gdal"
        }
    ]
}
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
      "filename":"/data/{}_wgs84_utm.las"
    }
  ]
}
```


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

## PotreeConverter

I use the [PotreeConverter](https://github.com/potree/PotreeConverter) to create interactive point clouds of all the data.

To generate a point cloud of the big mesquite, I used:

```
./PotreeConverter --overwrite -p big_mesquite_srer -o ~/potree_test -d 400 --output-format LAS -a RGB -q NICE --edl-enabled --show-skybox --title big_mesquite --description "SfM of mature mesquite on the Santa Rita Experimental Range, Arizona. June 2016 (~205 million points)" --source  ~/mesquite_ultra_mild_cleaned.las
```

To generate the Walnut Gulch Experimental Watershed with NAIP imagery, I used:

```
./PotreeConverter --overwrite -p wgew_2015 -o ~/potree_test -d 400 --output-format LAS -a RGB -q NICE --edl-enabled --show-skybox --title wgew_2015 --description "Walnut Gulch Experimental Watershed 2015 aerial lidar with NAIP (~2 billion points)" --source ~/gdrive/wgew/laz
```
Instructions for Setting up a linux VM to host Potree

[Setting up Apache on Linux](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Set_up_a_basic_working_environment)

```
sudo apt-get update
sudo apt-get install apache2
```

open `/etc/apache2/sites-available/000-default.conf` and edit the line 'DocumentRoot /var/www/html' to read ' DocumentRoot /home/username/htdocs'

```
sudo nano /etc/apache2/sites-available/000-default.conf
```

below 'DocumentRoot /var/www/html' add:

```
<Directory />
                Options FollowSymLinks
                AllowOverride None
                Require all denied
        </Directory>
        <Directory /home/USERNAME/htdocs/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Require all granted
        </Directory>
```

Restart Apache

```
sudo apachectl restart
```