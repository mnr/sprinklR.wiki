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

### New Internet

Setting up new internet or changing providers will require that you log the Raspberry Pi Irrigation into the new router, etc.

There are two ways to do this: If the old network still exists, or if the old network is gone.

#### If the old network still exists:

#### If the old network is gone:

Oh boy, is this a pain in the ass. You will need to lug a monitor and keyboard down to the Raspberry Pi, find all the proper connectors to connect HDMI and USB to a Raspberry Pi Zero, then log on. That's a big deal. When you've accomplished that...

1.  log into the Raspberry Pi. User: mnr, pass: rnm

2.  sudo raspi-config

3.  Use system settings:network settings to enter the new network SSID and password

4.  save, exit, logout, then turn off the power to the RPi. Give it a minute, then restart.

5.  If it is still reticent, you may have to `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`It should look like this. If the old network is still there, delete it.

    ``` c
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    country=US
      
    network={
        ssid="<YOUR NETWORK NAME>"
        psk="<YOUR NETWORK PASSWORD>"
        key_mgmt=WPA-PSK
    }
    ```

6.  Save and gracefully exit. Logout, reboot.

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

In my case, Comcast has advanced security that is blocking the Raspberry Pi.

In my case, the problem turned out to be a wifi repeater that was incompatible with a new xfinity router. I unplugged the router and the immediate problem disappeared.

I still experience a DHCP lease timeout. To fix that, I `sudo crontab -e` and set a reboot to happen ever two days.
