# Irrigation Dashboard

You can find the status of the irrigation system by looking at this [dashboard](https://niemannross.shinyapps.io/sprinklR_shiny/).

## Range of Days

This slider input provides a way to specify how many days before and after today to show. The maximum value is 183 (366/2) and is trimmed to January 1st and December 31st.

## MM of Water

![Dashboard - mm of water](photos/dashboard-mm%20of%20water.png)

This tab shows the history and forecast of several tracked values:

-   The vertical (Y) axis shows mm of water.

-   The horizontal (x) axis shows the day of the year. January 1st is 1. December 31st is 365 (366 on leap years)

-   **Rainfall** is the amount of rain reported by [meteo](https://open-meteo.com/)

-   **Evapotranspiration** is the amount of water expired by plants or evaporated into the air ([wikipedia](https://en.wikipedia.org/wiki/Evapotranspiration)). More plants or higher temperatures will result in higher evapotranspiration. When calculating for amount of irrigation, this value is subtracted from the amount of rainfall.

-   **Watered Zone 1** and **Watered Zone 2** show the amount of water provided by the irrigation system.

-   **Vertical bars** aren't in the legend, but represent the amount of water needed by zone one and zone two. Common wisdom says a garden needs 25.4 mm (one inch) of water per week. I've divided this by two (25.4/2 = 12.7) and set this amount for Tuesday and Thursday of each week.

## Seconds

![Seconds of Water](photos/dashboard-seconds%20of%20water.png)

This panel shows the amount of seconds each zone is opened and on what days.

## Status

![Status](photos/dashboard-status.png)

This panel shows system information useful for debugging.

### Last Heartbeat

This is the last time the Raspberry Pi executed `startup.R` and sent an [update record](https://niemannross.com/sprinklR/heartbeat_data.json). The entire software process is described at the [code](Code) page.

### Last Reboot

The date and time of the last time the Raspberry Pi was rebooted.

### I am

The IP address of the Raspberry Pi. Useful for ssh

### Day of Year

Today's day of year. January 1st is the first day of the year. December 31st is the 365th (or 366th on leap years.

## Editing the dashboard code

The dashboard code is an "R" shiny project. You'll find it at <https://shinyapps.io>. You'll need my account and password.

The actual code is located at <https://github.com/mnr/sprinklR/tree/main/inst/sprinklR%20shiny> .
