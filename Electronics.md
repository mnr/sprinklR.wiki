# Electronics

This system is driven by a Raspberry Pi Zero, controlling two relays, which in turn control the irrigation valves.

The plastic cover can be removed by simply pulling it away from the base. It is only held in place by a gasket.

## Log on

To log on to the Raspberry Pi, refer to the section in [Code](Code).

## Backside of controller

Showing relays and manual switch

## ![Front of Electronics](photos/electronicsFront.jpg) Frontside of controller

Showing the Raspberry Pi

![Rear of electronics](photos/electronicsRear.jpg)

## Raspberry Pi Zero

![](https://images.prismic.io/rpf-products/656a14be-ba7e-476d-94ff-3dba02c4050e_Pi%20ZERO%20Angle%201.jpg)

I used a Raspberry Pi Zero WH, which is the lowest power & price model of the Raspberry Pi. It has on board wireless.

Talk to it with ssh. Get on the local network, open a terminal, and use `ssh mnr@10.0.0.252`. Password is "rnm" - obviously low security.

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

Power for the Raspberry Pi comes from the phone charger plugged into the panel outlet.

## Raspberry Pi GPIO

| Board Pin | Color  | Function                       |
|:---------:|:------:|--------------------------------|
|     2     |  red   | 5vdc to zone 1 relay           |
|     4     |  red   | 5vdc to zone 2 relay           |
|     6     | black  | GND to zone 2 relay            |
|     9     | black  | GND to zone 1 relay            |
|    11     | white  | signal to zone 1 relay         |
|    13     | white  | signal to zone 2 relay         |
|    15     | yellow | manual switch zone 1           |
|    17     | black  | 3.3vdc to manual switch common |
|    19     |  blue  | manual switch zone 2           |

Refer to [pinout.xyz](https://pinout.xyz/) for a complete description of Raspberry Pi GPIO

## [Relays](#relayAnchor)

There are two relays - [Adafruit](https://www.adafruit.com/product/4409) STEMMA Non-Latching Mini Relay. These control the 24vac voltage to the irrigation valves.

![](https://cdn-shop.adafruit.com/970x728/4409-09.jpg)

| Common (COM)           | Normally Open (NO)                 | Normally Closed (NC) |
|---------------------|-------------------------------|--------------------|
| 24vac from transformer | Zone 1 or Zone 2 irrigation valves | Not used             |

## Manual Zone Switch

There is a small switch below the relays. Flip it "up" to turn on zone two. Center is automatic. Flip it "down" to turn on zone one. You **will not** see an immediate response - the Raspberry Pi samples it every minute. This switch is intended for checking the irrigation lines for leaks.
