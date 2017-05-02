# Hardware

* [[Raspberry Pi 3 Model B|https://www.raspberrypi.org/products/raspberry-pi-3-model-b/]]
* [[Raspberry Pi Touch Display|https://www.raspberrypi.org/products/raspberry-pi-touch-display/]]
* [[XBee Pro Module - ZB Series 2SC|https://www.digi.com/products/digi-xbee-rf-solutions/embedded-rf-modules-modems/digi-xbee-zigbee]]

# Wiring Diagram

Coming Soon.

# Software

1. Download [[Raspbian Jesse Lite|https://www.raspberrypi.org/downloads/raspbian/]] and burn to flash card.
2. Mount the flash card.
3. Create ```wpa-supplicant.conf``` in /boot
4. Create ```ssh``` in /boot
5. Unmount the flash card and boot up your RPi.
6. Run ```raspi-config``` and *CHANGE PASSWORD*, set locales, timezones, etc and reboot.
7. Update the system:
 ```shell
 sudo apt-get update
 sudo apt-get dist-upgrade
 sudo apt-get install -y pprompt
 ```
8. Install required software:
 ```shell
 Coming soon.
 ```
9. Clone the Tent-Controller repo:
 ```shell
 git clone https://github.com/mo-dgc/Tent-Controller.git
 ```
10. Run the installer:
 ```shell
 ~$ cd Tent-Controller
 ~/Tent-Controller$ sudo ./install/install.sh
 ```
