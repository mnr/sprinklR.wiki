## Change the watering schedule

This system uses a file named `waterByZone.RDS` to determine when to water and by how much. It is found on the Raspberry Pi at `/home/mnr/sprinklR/waterByZone.RDS`. Fortunately, you don't have to edit it by hand.

1.  Log onto the Raspberry Pi. You'll find instructions on the [code page](code).

2.  I assume you are working in the `sprinklR` directory. For example:

``` bash
mnr@raspberrypi:~/sprinklR $ pwd
/home/mnr/sprinklR
# if not, try this...
mnr@raspberrypi:cd sprinklR
```

3.  Use a text editor (nano is a good choice) to edit `R/edit_waterbyzone.R`. **Do Not Change** `update_waterbyzone.R` !! This is used by the main routine to add daily updates to waterByZone.

```         
mnr@raspberrypi:~ $ nano R/edit_waterByZone.R
```

3.  This will display the following code (I've removed the roxygen notes):

``` r

edit_waterByZone <- function(waterByZone) {
    # calculate last and first frost
    last_frost <- as.POSIXlt("2024-03-15")$yday + 1 # March 15
    first_frost <- as.POSIXlt("2024-10-01")$yday + 1 # October 1

    # how much to water in each zone
    mmWaterPerWeek <-  25.4 # one inch per week = 25.4 mm
    waterByZone["neededInFront",] <- c(rep(0, last_frost),
                        rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), first_frost - last_frost),
                        rep(0, 366 - first_frost))
    waterByZone["neededInRear",] <- c(rep(0, last_frost),
                                rep_len(c(0,mmWaterPerWeek/2,0,0,0,mmWaterPerWeek/2,0), first_frost - last_frost),
                                rep(0, 366 - first_frost))

    return(waterByZone)
  }
```

### Frost Dates

The system will not water before last frost (`last_frost`) and will not water after the first frost (`first_frost`). At first glance, *last* and *first* seems reversed, but think about the seasons for a minute and it makes sense.

Change these dates to whatever is currently accurate. I have used [Almanac](https://www.almanac.com/gardening/frostdates/OR/Portland) but there are others.

I have also read that watering doesn't need to start until the ground dries out. In Oregon, this is about mid-May, so I've adjusted the *last_frost* date...

Edit these two lines with the proper dates *in the correct format*:

``` r
    last_frost <- as.POSIXlt("2024-03-15")$yday + 1 # March 15
    last_frost <- as.POSIXlt("2024-05-15")$yday + 1 # tweak to wait for ground drying out.
    first_frost <- as.POSIXlt("2024-11-01")$yday + 1 # November 1
```

Then save your changes. In nano, use `control-O`.

Follow up with `control-x` to exit nano

### Daily Amount To Water

Every time the irrigation system runs, it checks to see how much water should be applied to each zone. There is a visual representation on the [dashboard](Dashboard).

This is controlled by the following lines of code. The units are millimeters of water. Conventional wisdom says you should irrigate to a depth of one inch per week. You'll see the first line converts this to 25.4 mm.

``` r
    # how much to water in each zone
    mmWaterPerWeek <-  25.4 # one inch per week = 25.4 mm
    waterByZone["neededInFront",] <- c(rep(0, last_frost),
                        rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), 
                                first_frost - last_frost),
                        rep(0, 366 - first_frost))
    
    waterByZone["neededInRear",] <- c(rep(0, last_frost),
                        rep_len(c(0,mmWaterPerWeek/2,0,0,0,mmWaterPerWeek/2,0), 
                                first_frost - last_frost),
                        rep(0, 366 - first_frost))
```

`waterByZone["neededInRear",]` and `waterByZone["neededInRear",]` are vectors with a length of 366. This provides one value for every day of the year, including leap year. If you are going to mess with these values, it is important to respect that length or the update will break.

You can use any method to define those 366 days. My code breaks the vector into three concatenated sections:

1.  Days before last frost: `rep(0, last_frost)`

2.  Days actually being watered: `rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), first_frost - last_frost))`

    1.  The first component of `rep_len` is seven values for each day of the week. For example, the front zone only waters on day three and day five : `c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0)`

    2.  The second component is how many times to repeat these values *by length*. `rep_len()` will return a vector exactly the length specified: `first_frost - last_frost`

3.  The remainder days to fill out 366: `rep(0, 366 - first_frost)`

Edit these values (carefully) then save your work.

### Apply the changes

After making these changes, you are ready to update the data used by the irrigation system.

``` bash
mnr@raspberrypi:~/sprinklR $ R
R version 4.3.1 (2023-06-16) -- "Beagle Scouts"
# ... R startup message removed

> source("R/edit_waterByZone.R")
> wbz <- readRDS("waterByZone.RDS")
> wbz # this will display the current waterByZone matrix

# Check to see if your edits are correct
> edit_waterByZone(wbz)
# You'll see a slight pause and, if all goes well, no errors.
# if all is good, apply the changes
> wbz <- edit_waterByZone(wbz)
> saveRDS(wbz,"/home/mnr/sprinklR/waterByZone.RDS")
> q()
Save workspace image? [y/n/c]: n
mnr@raspberrypi:~/sprinklR $
```

You can check to make sure `waterByZone.RDS` has been updated with today's date.

``` bash
mnr@raspberrypi:~/sprinklR $ ls -al
total 132
drwxr-xr-x 6 mnr mnr  4096 Oct 12 11:57 .
drwxr-xr-x 8 mnr mnr  4096 Apr 24 22:15 ..
-rw-r--r-- 1 mnr mnr  3794 Oct 12 11:54 create_waterByZone.Rout
...
-rw-rw-rw- 1 mnr mnr  2914 Oct 12 12:28 waterByZone.RDS
mnr@raspberrypi:~/sprinklR $ 
```

Congratulations, you've updated the watering schedule.

*Unfortunately*, the [dashboard](Dashboard) won't be updated until the next time the system runs. Check back tomorrow.
