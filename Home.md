# Development boards

Self help info on development boards used.

## RPi-3

 - GPIO pinout:
<img src = https://az835927.vo.msecnd.net/sites/iot/Resources/images/PinMappings/RP2_Pinout.png width ="700" >

 - address: pi@192.168.1.100
 - set static ip: *sudo nano /etc/dhcpcd.conf*
 - add: 
```
interface wlan0

static ip_address=192.168.x.x
static routers=192.168.x.x
static domain_name_servers=192.168.x.x (same as above) 

```
 - i2c tools:
```terminal
sudo apt-get install python-smbus
sudo apt-get install i2c-tools
```
check */etc/modprobe.d/raspi-blacklist.conf* and comment out *blacklist i2c-bcm2708*

`sudo i2cdetect -y 1` (bus-1)
## Beaglebone

## Jetson
