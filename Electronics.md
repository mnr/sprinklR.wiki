This system is driven by a Raspberry Pi Zero, controlling two relays, which in turn control the irrigation valves.

## Raspberry Pi Zero

![](https://images.prismic.io/rpf-products/656a14be-ba7e-476d-94ff-3dba02c4050e_Pi%20ZERO%20Angle%201.jpg)

I used a Raspberry Pi Zero WH, which is the lowest power & price model of the Raspberry Pi. It has on board wireless.

You can talk to it with ssh. Get on the local network, open a terminal, and use `ssh mnr@10.0.0.252`. Password is "rnm" - obviously low security.

```{bash}
mnr@raspberrypi:~ $ cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 11 (bullseye)"
NAME="Raspbian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```

It's a raspberry pi zero wh

![Front of Electronics](photos/electronicsFront.jpg){width="313"}

![Rear of electronics](photos/electronicsRear.jpg){width="309"}

-   There is a small switch below the relays. The Raspberry Pi checks it every minute. Flip it "up" to turn on zone one. Center is automatic. Flip it "down" to turn on zone two. You will not see an immediate response - it is checked every minute. This is intended for checking the irrigation lines for leaks.
