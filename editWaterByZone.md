## Change the watering schedule

This system uses a file named `waterByZone.RDS` to determine when to water and by how much. It is found on the Raspberry Pi at `/home/mnr/sprinklR/waterByZone.RDS`. Fortunately, you don't have to edit it by hand.

1.  Log onto the Raspberry Pi. You'll find instructions on the [code page](code).

2.  You'll need to be working in the same directory as `waterByZone.RDS`

```         
mnr@raspberrypi:~ $ cd sprinklR/R/
```

3.  Use a text editor (nano is a good choice) to edit `update_waterbyzone.R`

```         
mnr@raspberrypi:~ $ nano create_waterByZone.R
```

3.  This will display the following code (I've removed the roxygen notes):

``` r

create_waterByZone <- function(forceWrite = TRUE) {
  if (forceWrite) {
    # calculate last and first frost
    last_frost <- as.POSIXlt("2024-03-15")$yday + 1 # March 15
    first_frost <- as.POSIXlt("2024-10-06")$yday + 1 # October 6

    # how much to water in each zone
    mmWaterPerWeek <-  25.4 # one inch per week = 25.4 mm
    irrigateVector <- c(rep(0, last_frost),
                        rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), first_frost - last_frost),
                        rep(0, 366 - first_frost))

    # preserve rainfall history if it exists -------
    # does waterByZone already exist?
    if (file.exists("waterByZone.RDS")) {
      # if yes, load it in.
      waterByZone <- readRDS("waterByZone.RDS")
      rainfallVector <- waterByZone["rainfall",] # retrieve rainfall
      secondsWateredFront <- waterByZone["secondsWateredInFront",]
      secondsWateredRear <- waterByZone["secondsWateredInRear",] # retrieve seconds watered front and rear
    } else {
    # if no, define rainfallVector, seconds watered
    rainfallVector <- c(rep(0, 366))
    secondsWateredFront <- rep(0,366)
    secondsWateredRear <- rep(0,366)
    }

    waterByZone <- matrix(
      data = c(
        rainfallVector,
        irrigateVector,
        irrigateVector,
        c(rep(0, 366)),
        c(rep(0, 366)),
        secondsWateredFront,
        secondsWateredRear,
        c(rep(0,366))
      ),
      byrow = TRUE,
      nrow = 7,
      dimnames = list(
        c(
          "rainfall",
          "neededInFront",
          "neededInRear",
          "wateredInFront",
          "wateredInRear",
          "secondsWateredInFront",
          "secondsWateredInRear",
          "evapotranspiration"
        )
      )
    )

    saveRDS(waterByZone, "waterByZone.RDS")
  }
}
```

### Frost Dates

The system will not water before last frost (`last_frost`) and will not water after the first frost (`first_frost`). At first glance, *last* and *first* seems reversed, but think about the seasons for a minute and it makes sense.

Change these dates to whatever is currently accurate. I have used [Almanac](https://www.almanac.com/gardening/frostdates/OR/Portland) but there are others.

Edit these two lines with the proper dates *in the correct format*:

``` r
    last_frost <- as.POSIXlt("2024-03-15")$yday + 1 # March 15
    first_frost <- as.POSIXlt("2024-11-01")$yday + 1 # November 1
```

Then save your changes. In nano, use `control-O`.

### Daily Amount To Water

Every time the irrigation system runs, it checks to see how much water should be applied to each zone. There is a visual representation on the [dashboard](Dashboard).

This is controlled by the following lines of code. The units are millimeters of water. Conventional wisdom says you should irrigate to a depth of one inch per week. You'll see the first line converts this to 25.4 mm.

``` r
    # how much to water in each zone
    mmWaterPerWeek <-  25.4 # one inch per week = 25.4 mm
    desiredIrrigationFront <- c(rep(0, last_frost),
                        rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), 
                                first_frost - last_frost),
                        rep(0, 366 - first_frost))
    
    desiredIrrigationRear <- c(rep(0, last_frost),
                        rep_len(c(0,mmWaterPerWeek/2,0,0,0,mmWaterPerWeek/2,0), 
                                first_frost - last_frost),
                        rep(0, 366 - first_frost))
```

`desiredIrrigationFront` and `desiredIrrigationRear` are vectors with a length of 366. This provides one value for every day of the year, including leap year. If you are going to mess with these values, it is important to respect that length or the update will break.

You can use any method to define those 366 days. My code breaks the vector into three concatenated sections:

1.  Days before last frost: `rep(0, last_frost)`

2.  Days actually being watered: `rep_len(c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0), first_frost - last_frost))`

    1.  The first component of `rep_len` is seven values for each day of the week. For example, the front zone only waters on day three and day five : `c(0,0,mmWaterPerWeek/2,0,mmWaterPerWeek/2,0,0)`

    2.  The second component is how many times to repeat these values *by length*. `rep_len()` will return a vector exactly the length specified: `first_frost - last_frost`

3.  The remainder days to fill out 366: `rep(0, 366 - first_frost)`

Edit these values (carefully) then save your work.

### Run this function

After making these changes, you are ready to update the data used by the irrigation system.

``` bash
mnr@raspberrypi:~/sprinklR $ Rscript R/create_waterByZone.R 
```

You'll see a slight pause and, if all goes well, no errors. Congratulations, you've updated the watering schedule.

*Unfortunately*, the [dashboard](Dashboard) won't be updated until the next time the system runs. Check back tomorrow.
