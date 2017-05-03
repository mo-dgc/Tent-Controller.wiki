# Hardware

* [[Raspberry Pi 3 Model B|https://www.raspberrypi.org/products/raspberry-pi-3-model-b/]]
* [[Raspberry Pi Touch Display|https://www.raspberrypi.org/products/raspberry-pi-touch-display/]]
* [[XBee Pro Module - ZB Series 2SC|https://www.digi.com/products/digi-xbee-rf-solutions/embedded-rf-modules-modems/digi-xbee-zigbee]]

# Wiring Diagram

Coming Soon.

# Install Raspbian to SD Card
First thing you need to do is to download [[Raspbian Jesse Lite|https://www.raspberrypi.org/downloads/raspbian/]].  They have instructions for installing this on the site, so I will not recreate those instructions here.  If you are curious, you can look [[here|Installing Raspbian from Mac]] to see how I do this on my Mac.

# Configure SD card for headless first boot
If you don't want to hook up a keyboard and monitor to your Raspberry Pi, you can use the following instructions to get your Pi booted and on your wireless network.  By default, SSH is disabled due to security concerns.

1. Insert the SD card so it is mounted on your system. On my system, this is mounted at ```/Volumes/boot```
2. Create ```wpa-supplicant.conf``` in /boot
	```
	update_config=1
	ctrl_interface=/var/run/wpa_supplicant
	network={
		scan_ssid=1
		ssid="PutYourWirelessSSIDHere"
		psk="PutYourWirelessPasswordHere"
	}
	```
4. Create blank file named ```ssh``` in /boot
	```shell
	touch /Volumes/boot/ssh
	```
5. Eject the SD card, insert into your RPi and boot it up.

# Setting up your Raspberry Pi
Your Raspberry Pi should be able to boot up and join your wifi automatically.  You can use an application such as [[Fing|https://www.fing.io]] to discover the IP address of your Pi.

1. Log into your Pi, either remotely via SSH, or locally if you have a monitor and keyboard attached.
2. Run ```raspi-config``` and *CHANGE PASSWORD*, set locales, timezones, etc and reboot.
3. Update the system:
	```shell
	sudo apt-get update
	sudo apt-get -y upgrade
	sudo apt-get install -y pprompt
	```
4. Install required software:
   ```shell
   sudo apt-get -y install git-core
   ```
9. Clone the Tent-Controller repo:
	```shell
	git clone https://github.com/mo-dgc/Tent-Controller.git
	```
10. Run the installer:
	```shell
	~$ cd Tent-Controller
	~/Tent-Controller$ ./install.sh
	```
