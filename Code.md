# How this works: the code

This system is mainly written in R. That's the language I'm most comfortable with, so deal with it.

## New SD card

To start a fresh install, buy a new SD card. Minimum 32 gb, type A1. Use [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/getting-started.html#imager-install) to write an OS for RPI Zero W (The current irrigation system runs on a RPi Zero WH, not a RPi Zero 2)

- Disable SSH

- Enable [Raspberry Pi Connect](https://www.raspberrypi.com/software/connect/)

- download the code from <https://github.com/mnr/sprinklR/tree/main> . This will be a zip file. Unpack it, then copy the entire sprinklR directory to the main directory of this new SD card. This will show up under /boot/firmware on the RPi.

Go downstairs, turn off the irrigation power, then swap cards in the RPi. Green light should blink, then flicker.

## Log on

I used to use ssh to log on, but miscreants were trying to get in via this pathway. I've switched to [Raspberry Pi Connect](https://www.raspberrypi.com/software/connect/) which uses a logon plus 2FA. If you turned on RPi connect with the install, you should be able to see the RPi without further ado. It's a bit laggy, but how slick! (remote shell is slightly snappier, but you'll need linux chops to make it work)

## R

You'll need to install R on the Raspberry Pi for any of this to work. Use instructions found at [R4pi.org](https://r4pi.org/). The last time I tried this it didn't work.

instead...

```         
sudo apt update
sudo apt install r-base r-base-dev
# because you installed r-base-dev, you might not need these following two packages
# sudo apt install libssl-dev
# sudo apt install libcurl4-openssl-dev
```

You'll also need to install the sprinklR package (don't use devtools::install_github - it requires a bunch of unnecessary compiles)

``` r
# first - start R from the bash prompt - R
install.packages("remotes")
remotes::install_github("mnr/rpigpior")
remotes::install_github("mnr/sprinklR")
# install.packages("curl")
install.packages("httr2")
```

Quit R, then create the following directories and files:

``` bash
mkdir sprinklR
```

If you are rebuilding an existing system (for example: a new SD card) this is a good time to copy over your backup of `/home/mnr/sprinklR/waterByZone.RDS` . The easy way to do this is to copy that file to the /boot drive of the sd card being placed in the RPi. As mentioned above, this file (and the sprinklR code, if you copied that from github) will show up under `/boot/firmware`.

Copy these files from `/boot/firmware` to `mnr/sprinklR`

- waterByZone.RDS (if you copied the working version from the old card, you'll have up-to-date records)

- the entire inst directory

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

I've had problems with comcast dhcp lease expirations and have chosen to use the sledgehammer approach of rebooting once per day (at 20:00) and setting cron to run the sprinkler script at 20:30.

Note that I did not set the program to run at reboot (cron language is @reboot). This way, if you reboot the pi several times, it will still only run once per day instead of each time you power down/up.

This problem went away when I switched to Quantum Fiber

``` bash
# This is setup via sudo crontab -e
0 20 * * * /sbin/shutdown -r now
```

## inst/startup.R

`cron` runs [sprinklR/inst/startup.R](https://github.com/mnr/sprinklR/blob/main/inst/startup.R).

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
