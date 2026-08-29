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

The password is located in my password file. Search for "sprinklR"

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

``` bash
# This is setup via crontab -e
# m h  dom mon dow   command
* * * * * Rscript /home/mnr/sprinklR/inst/manualIrrigation.R
30 20 * * * Rscript /home/mnr/sprinklR/inst/startup.R
```

``` bash
# This is setup via sudo crontab -e
0 20 * * * /sbin/shutdown -r now
```

## inst/startup.R

`cron` runs [inst/startup.R](https://github.com/mnr/sprinklR/blob/main/inst/startup.R).

## sprinklR/R/howmuchtowater.R

This is called by startup.R to calculate how much water is needed, given rainfall and evapotranspiration. <https://github.com/mnr/sprinklR/blob/main/R/howMuchToWater.R>

## sprinklR/R/conv_mm_to_duration.R

Converts mm of water to seconds to open valves. <https://github.com/mnr/sprinklR/blob/main/R/conv_mm_to_duration.R>

## sprinklR/R/update_waterbyzone.R

update waterByZone with current forecast. <https://github.com/mnr/sprinklR/blob/main/R/update_waterbyzone.R>

## sprinklR/inst/manualIrrigation.R

cron runs this script every minute. It handles the request to manually turn on/off zone 1 or zone 2. <https://github.com/mnr/sprinklR/blob/main/inst/manualIrrigation.R>

## sprinklR/R/send_heartbeat.R

Let the web page know we are alive and working. <https://github.com/mnr/sprinklR/blob/main/R/send_heartbeat.R>

## sprinklR/inst/niemannross_sprinklR/heartbeat.php

View this code at <https://github.com/mnr/sprinklR/blob/main/inst/niemannross_sprinklR/heartbeat.php>

This runs at <http://niemannross.com/sprinklR/heartbeat.php> and is called by `send_heartbeat(waterByZone)`. heartbeat.php accepts a copy of the current `waterByZone` data object in json format. It then adds a "modified" day/time to the data, then stores it to [`heartbeat_data.json`](https://niemannross.com/sprinklR/heartbeat_data.json), which is used by the [dashboard](Dashboard).
