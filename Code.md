# How this works: the code

This system is mainly written in R. That's the language I'm most comfortable with, so deal with it.

## Log on

Log on to the Raspberry Pi with ssh. You'll find the current address by looking at Dashboard::Status::I am ([Maybe this link works](https://niemannross.shinyapps.io/sprinklR_shiny/_w_445cfbd6/#tab-4686-3)). This number may change depending on the whim of the router/dhcp. Here is a screen shot with the current address circled:

![](photos/dashboard-status-ip-highlighted.png)

Get onto the local network, then open a terminal window. A typical log-in looks like this:

``` bash
mnr@Marks-MacBook-Pro ~ % ssh mnr@10.0.0.252
mnr@10.0.0.252's password: 
```

The password (last I checked) is "rnm"

## R

You'll need to install R on the Raspberry Pi for any of this to work. Use instructions found at [R4pi.org](https://r4pi.org/)

You'll also need to install the sprinklR package:

```{r}
# log into the RPi with ssh: ssh mnr@10.0.0.252
# start R: R
devtools::install_github("mnr/sprinklR")
```

## cron

`cron` is a linux system command that runs specified programs at specified times. This irrigation system all starts with cron.

I've had problems with dhcp lease expirations and have chosen to use the sledgehammer approach of rebooting once per day (at 20:00) and setting cron to run the sprinkler script at 20:30.

Note that I did not set the program to run at reboot (cron language is @reboot). This way, if you reboot the pi several times, it will still only run once per day instead of each time you power down/up.

NOTE: the following is old code

```{bash}
mnr@raspberrypi:~ $ crontab -l
0 18 * * * Rscript /home/mnr/sprinklR/inst/startup.R
* * * * * Rscript /home/mnr/sprinklR/inst/manualIrrigation.R
```

NOTE: the following is the current code

``` bash
# m h  dom mon dow   command
0 20 * * * /sbin/shutdown -r now
* * * * * Rscript /home/mnr/sprinklR/inst/manualIrrigation.R
30 20 * * * Rscript /home/mnr/sprinklR/inst/startup.R
```

## startup.R

~~cron runs this script every day at 18:00.~~ cron runs this code when the system is rebooted. The code for all subroutines can be found in the R folder in this repository.

```{r}
# startup script. Runs at boot

# install.packages("httr2")
# install.packages("devtools")

# library(devtools)
library(httr2)
library(sprinklR)
library(rpigpior)

sinkFile <- file("/home/mnr/sprinklR/sprinklR_log.txt", open = "at")

sink(file = sinkFile,
     append = TRUE,
     type = "message"
     )

sink(file = sinkFile,
     append = TRUE,
     type = "output"
     )

logStatus <- function(theMessage) {
  print(paste(date(), theMessage))
}

logStatus("start of run")

yearDay <- as.POSIXlt(Sys.Date())$yday + 1

# create_waterByZone() #create a fresh copy of this matrix

waterByZone <- readRDS("/home/mnr/sprinklR/waterByZone.RDS") # retrieve zone watering matrix

waterByZone <- update_waterbyzone(waterByZone, yearDay) # update with current forecasts

# Calculate needed irrigation ---------------------------------------------
waterByZone <- howMuchToWater(waterByZone,yearDay)

# Trigger irrigation ------------------------------------------------------

# water in front
logStatus("Start of front zone water")
waterFrontSeconds <- conv_mm_to_duration(waterByZone["wateredInFront",yearDay])
irrigate(1, waterFrontSeconds) # turn on front yard
waterByZone["secondsWateredInFront", yearDay] <- waterFrontSeconds

# water in rear
logStatus("Start of rear zone water")
waterRearSeconds <- conv_mm_to_duration(waterByZone["wateredInRear",yearDay])
irrigate(2, waterRearSeconds) # turn on back yard
waterByZone["secondsWateredInRear", yearDay] <- waterRearSeconds

# save all of these calculations
saveRDS(waterByZone, "/home/mnr/sprinklR/waterByZone.RDS")

# Send a heartbeat --------------------------------------------------------

send_heartbeat(waterByZone)

logStatus("end of run")
sink()

```

## howmuchtowater.R

This is called by startup.R to calculate how much water is needed, given rainfall and evapotranspiration.

```{r}
# howMuchToWater()

#' How Much To Water each day
#'
#' compares rainfall from yesterday, today, and tomorrow
#'    minus evapotranspiration
#'    against today's needed amount of water
#'
#' @param waterByZone matrix showing rainfall, needed and watered
#' @param yearDay day of the year. January 1 = 1
#'
#' @return updated WaterByZone
#' @export
#'
#' @examples
howMuchToWater <- function(waterByZone, yearDay) {
  # get the sum rainfall for day before yesterday, yesterday, today, tomorrow, and day after tomorrow

  recentRainfall <-
    sum(waterByZone["rainfall", (yearDay - 1):(yearDay + 1)])
  recentEVOTRP <- sum(waterByZone["evapotranspiration", (yearDay - 1):(yearDay + 1)])

  # calculate needed water for front zone
  if (waterByZone["neededInFront", yearDay] > 0) {
    neededRain <- waterByZone["neededInFront", yearDay] - recentRainfall + recentEVOTRP
    waterByZone["wateredInFront", yearDay] <- ifelse(neededRain <= 0, 0, neededRain)
  } else {
    waterByZone["wateredInFront", yearDay] <- 0
  }

  # calculate needed water for rear zone
  if (waterByZone["neededInRear", yearDay] > 0) {
    neededRain <- waterByZone["neededInRear", yearDay] - recentRainfall + recentEVOTRP
    waterByZone["wateredInRear", yearDay] <- ifelse(neededRain <= 0, 0, neededRain)
  } else {
    waterByZone["wateredInRear", yearDay] <- 0
  }

  return(waterByZone)
}

```

## conv_mm_to_duration.R

```{r}

#' conv_mm_to_duration
#'
#' Converts mm of water to seconds to open valves
#'
#' emitters are spaced every 254 mm and emit 946353 mm^3 per hour
#'
#' @param mmOfWater depth of desired water column
#'
#' @return Seconds to open valve based on above assumptions
#' @export
#'
#' @examples
conv_mm_to_duration <- function(mmOfWater) {

  # convert GPH to mm3/second
  emitterGPH <- .25 # emitters put out .25 gph
  emitterGPsec <- emitterGPH / 60 / 60
  mm3_per_gallon <- 3.785e+6
  emitter_mm3_sec <- emitterGPsec * mm3_per_gallon

  # calculate the volume to be filled with water
  emitterDistance_mm <- 254
  volumeToFill <- mmOfWater * emitterDistance_mm * emitterDistance_mm

  # how long to fill the volume with water?
  secondsOpenValve <- volumeToFill / emitter_mm3_sec

  return(secondsOpenValve)
}

```

## manualIrrigation.R

cron runs this script every minute. It handles the request to manually turn on/off zone 1 or zone 2

```{r}
# Handle a request for manual irrigation

# cron runs every minute
# This program watches for a two way switch
# position one turns on zone 1
# position two turns on zone 2
# position central returns to automatic

library(sprinklR)
library(rpigpior)

zoneToPin <- c(15, 19)

while (rpi_get(zoneToPin[1])) {
    irrigate(1,30)
}

while (rpi_get(zoneToPin[2])) {
  irrigate(2,30)
}
```

## heartbeat.php

This is located at <http://niemannross.com/sprinklR/heartbeat.php> and is called by `send_heartbeat(waterByZone)`. heartbeat.php accepts a copy of the current `waterByZone` data object in json format. It then adds a "modified" day/time to the data, then stores it to [`heartbeat_data.json`](https://niemannross.com/sprinklR/heartbeat_data.json), which is used by the [dashboard](Dashboard).

```{php}
<?php

  // Takes raw data from the request
  $json = file_get_contents('php://input');

  // check for valid json input
  if (isset($json['wbz_rainfall'])) {

    // add dateTime to json
    $json_tmp = json_decode($json, true) ;
    $json_tmp['modified'] = date("Y-m-d H:i:s") ;
    $json = json_encode($json_tmp) ;

    // save to a local file
    $fp = fopen("heartbeat_data.json", "w") ;
    fwrite($fp, $json) ;
    fclose($fp);
  }

  exit();
?>



```
