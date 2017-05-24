# small Unmanned Aerial Vehicles (sUAS)

DJI Phantom 3 Professional and Phantom 4 quad copters were flown on the SRER plots. Each electric motor quadcopter weighs ~1.5 kg. The Phantoms were equipped with near identical cameras: 12.4 MP Sony EXMOR 1/2.3” (4000×3000 pixels) and a 20 mm (35 mm format equivalent ) f/2.8 focus lens set at ∞. Field of view was 94° with 4 mm focal length. Average jpeg image size was 5.2 mb. The sensor has a rolling shutter read out 0.0033 seconds. Remote control and live video feed frequency 2.4 GHz. 

Missions were programmed with an auto pilot app: Altizure v. 3.0 for Ipad (www.altizure.com), on a Apple Ipad Mini 3 tablet. Each plot flew 5 autonomous missions using Altizure mission planning app. The sUAS flew 20-25 m above ground level at 4-5 m/second ground speed
yielding spatial resolution of 8-10 mm and image footprints of 31 m x 23 m.
* First mission were all nadir images. The aircraft makes imaging passes flying right and left, perpendicular to the front of the aircraft. 75%-80% forward and side overlap. Constant heading.
* Missions 2, 3, 4, and 5 take images with same overlap, speed, lateral flying, but with 43° oblique images. 
* Each mission captured the entire AOI with the sensor faced in a constant heading. For example, facing north for an entire mission, then south, etc. To image the same AOI with oblique images, the fight paths were horizontally offset from flying directly over the top of the plot by 15-20 m
* Each plot was imaged ~900-1000 times. The plots had slight variations in size due to inconsistent transect spacing.
* It took approx. 7-10 minutes to fly a single mission. An entire plot (5 missions) took approx. 1 hour with landing, changing batteries, and relaunching.
* Flights were generally 15-20 minutes long until 20-25% battery remaining. Each plot required 3 batteries to complete.
* Pilot: Jeffrey Gillan, Remote Pilot Certificate with small UAS rating, #3969325

# Structure from Motion

|sUAS|Location|Date|Projection|ESPG|RMSE_z [cm]|RMSE_h [cm]|
|----|--------|----|----------|----|-----------|-----------|
|ebee|Kendall Grassland|9/20/2015|WGS84|4326|&plusmn;0.096|&plusmn;1.0|
|ebee|Lucky Hills Shrubland|9/20/2015|WGS84|4326|&plusmn;0.096|&plusmn;1.0|
|Phantom4|SRER|8/24/2016|WGS84 UTM Zone 12N|32612|&plusmn; |&plusmn; |
|Firefly6|SRER|6/28/2016|N/A|N/A|&plusmn; |&plusmn; |

### sUAS sfm 

SRER sUAS models were georeferenced based on the GCPs established with the [Leica dGPS]()

|sUAS|Location|Camera|Date|RMSE_z [cm]|RMSE_h [cm]|PPSM (p/m^2)|
|----|--------|------|----|-----------|-----------|------------|
|Sensefly eBee Ag|Lucky Hills|MultiSPEC|10/8/2015|&plusmn;25cm?|&plusmn;50cm?|5-140|
|Sensefly eBee Ag|Kendall Grassland|MultiSPEC|10/8/2015|&plusmn;25cm?|&plusmn;50cm?|5-100| 
|DJI Phantom4|Santa Rita Woodland|DJI x|8/17/2016|&plusmn;1|&plusmn;2|12,000 - 34,000|
|DJI Phantom4|Santa Rita Woodland|DJI x|9/28/2016|&plusmn;1|&plusmn;2|12,000 - 34,000|
|BirdseyeView Firefly6|Santa Rita Woodland|Sony a6000|3/17/2016|&plusmn;3|&plusmn;8|?|
|BirdsEyeView Firefly6|Santa Rita Woodland|Sony a6000|6/28/2016|&plusmn;3|&plusmn;8|?|

### Terrestrial sfm

Terrestrial sfm models were generated from the Sony a6000 and the DJI Osmo

|Location|Camera|Date|Projection|ESPG|RMSE_z [cm]|RMSE_h [cm]|GCP|GCP RMSE [cm]|PPSM (p/m^2)|
|--------|------|----|----------|----|-----------|-----------|---|-------------|------------|
|SRER Opuntia|a6000|6/8/2016| | | | | | | | 
|SRER Mesquite|a6000|6/8/2016| | | | | | | | 
|SRER Mesquite|Osmo| | | | | | | | | 
|SRER Grasses|a6000| | | | | | | | |
|SRER plot 4|DJI Osmo| | | | | | | | | 
|SRER plot x|DJI Osmo| | | | | | | | | 