This wiki collects everything I know about the irrigation system I built for 1804 SE 33rd. I'll provide as much information as I can gather - hopefully you're just curious, rather than having to fix it.

In brief, here is what you are looking at:

-   The [power box](Electrical) provides two voltages: 5vdc for the electronics and 24vac for the irrigation valves

-   The [controller](Electronics) is a Raspberry Pi Zero, controlling two relays, which control power for the irrigation valves

    -   There is a small switch below the relays. The Raspberry Pi checks it every minute. Flip it "up" to turn on zone one. Center is automatic. Flip it "down" to turn on zone two. You will not see an immediate response - it is checked every minute. This is intended for checking the irrigation lines for leaks.

-   The [code](Code) to run the project is written in R and present in this github repository

-   The [irrigation](Plumbing) valves are standard lawn watering valves, available from Home Depot or other hardware store.

I've broken this out into separate pages for more detail.

Mark Niemann-Ross Spring 2024
