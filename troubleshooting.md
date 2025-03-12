## Troubleshooting

Yep. Sometimes things go wrong. Here's a methodical process to get things write again.

### Power

If there aren't blinkenlights, first check the power. To confirm there is power to the irrigation system, look at the bottom of the circuit board, enclosed in the clear plastic jar. It's pictured below, in the center of everything.

![](photos/mainBoard.jpg)

The circuit board is on the bottom. Look up and you should see a small green light. If you can't find it, turn off the lights and it will become evident.

If there isn't any light, there isn't any power. Start with the power switch located on the junction box to the right. That switch should be UP. Sometimes people fiddle with it, assuming it will turn on a light over the washing machines.

Still no green light? Is the junction box actually plugged in? Sometime people will unplug the irrigation system to run boot driers or trouble lights. Plug it back in, the system will reboot.

Still no green light? Have you checked the fuse box?

Try plugging a light into the system junction box (on the right of the above picture). Is there power to that outlet. If no, you still don't have power somehow.

### Missing Heartbeat

Open the irrigation system [dashboard](Dashboard). You should be able to see the live version by pointing a browser at <https://niemannross.com/sprinklR> . That will then bounce over to <https://niemannross.shinyapps.io/sprinklR_shiny/> If that isn't happening, have you checked <https://niemannross.com>? It's not essential for the system to work, but there is something askew. The dashboard is actually hosted at <https://www.shinyapps.io/>

There are four tabs: *MM of Water*, *Seconds*, *Status*, and *Raw Data*. Click on the *Status* tab - looks like the following

![](photos/dashboard-status.png)

The first line in the right column is labeled *Last Heartbeat*: followed by a date. That date and time should be last night. The system runs at roughly 21:00 every night; when it does, it updates the heartbeat. If the heartbeat is out of date, the system either isn't running or isn't updating the dashboard.

*Day of the Year*: also shows the last time the irrigation system woke up in terms of how many days since January 1st. If you google "What day of the year is it" you can find out what that value should be.

If the heartbeat is out of date, your easiest strategy is to simply **reboot** the system. Turn off the power at the switch box to the right of the system. The green light will go off. Count to ten, then switch it back on. The green light will flicker, then go solid.

The dashboard isn't updated until evening, so you won't see an immediate change in the heartbeat value. Check it tomorrow morning.

Comcast routers come with an app I can run on my phone. Your internet provider may have something similar. This app lists the Raspberry Pi and all information. It should look something like this:

![](photos/comcast_gateway_app.png)

### Raspberry Pi Connects, but Drops Out

I noticed that rebooting the Raspberry Pi will get it back online for about a day ( *Last Heartbeat* is only one day past *Last Reboot* ). Repeated reboots do not fix this. The Comcast app (shown above) will show the Raspberry Pi as offline or without an IP address.

I was also unable to log on to the Raspberry Pi. (Logging on to the RPi is discussed on the [Code](Code) page). Either ssh did not get a response, or I was able to ssh, but unable to enter a password.

![](photos/rpi_unabletoconnect.png)

In my case, Comcast has advanced security that is blocking the Raspberry Pi. *I'm still debugging this problem.*
