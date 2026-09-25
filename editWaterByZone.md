## Change the watering schedule

This system uses a file named `waterByZone.RDS` to determine when to water and by how much. It is found on the Raspberry Pi at `/home/mnr/sprinklR/waterByZone.RDS`. Fortunately, you don't have to edit it by hand.

1.  Log onto the Raspberry Pi. You'll find instructions on the [code page](code).

2.  run `edit_waterByZone()` . The conversation will look like this...

    ``` R
    > edit_waterByZone()
    [1] "Currently, irrigation starts on April 16"
    Enter the date irrigation should start (yyyy-mm-dd): 2026-04-16
    [1] "Currently, irrigation ends on October  1"
    Enter the date irrigation should end (yyyy-mm-dd): 2026-09-15
    [1] "Currently, the front zone receives 35.4 mm of water per week"
    How many mm of water per week in front zone: 35.4
    [1] "Currently, the rear zone receives 25.4 mm of water per week"
    How many mm of water per week in rear zone: 25.4
    [1] ""
    [1] "===== Summary of new values ====="
    [1] "Irrigation will start on April 16"
    [1] "Irrigation will end on September 15"
    [1] "The front zone will receive 35.4 mm ( 1.39 inches) of water per week"
    [1] "The rear zone will receive 25.4 mm ( 1 inches) of water per week"
    Are these values correct?  (Yes/no/cancel) y
    > 
    ```

    If you're interested, [here is the code](https://github.com/mnr/sprinklR/blob/main/R/edit_waterByZone.R) for `edit_waterByZone()`

## Frost Dates

The system will not water before last frost (`last_frost`) and will not water after the first frost (`first_frost`). At first glance, *last* and *first* seems reversed, but think about the seasons for a minute and it makes sense.

Change these dates to whatever is currently accurate. I have used [Almanac](https://www.almanac.com/gardening/frostdates/OR/Portland) but there are others.

I have also read that watering doesn't need to start until the ground dries out. In Oregon, this is about mid-May, so I've adjusted the *last_frost* date...

### Daily Amount To Water

Every time the irrigation system runs, it checks to see how much water should be applied to each zone. There is a visual representation on the [dashboard](Dashboard).

This is controlled by the following lines of code. The units are millimeters of water. Conventional wisdom says you should irrigate to a depth of one inch per week.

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
