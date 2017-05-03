# Hardware

* [[Raspberry Pi 3 Model B|https://www.raspberrypi.org/products/raspberry-pi-3-model-b/]]
* [[Raspberry Pi Touch Display|https://www.raspberrypi.org/products/raspberry-pi-touch-display/]]
* [[XBee Pro Module - ZB Series 2SC|https://www.digi.com/products/digi-xbee-rf-solutions/embedded-rf-modules-modems/digi-xbee-zigbee]]

# Wiring Diagram

Coming Soon.

# Install Raspbian to SD Card
First thing you need to do is to download [[Raspbian Jesse Lite|https://www.raspberrypi.org/downloads/raspbian/]].  They have instructions for installing this on the site, so I will not recreate those instructions here.  I will show how I installed on my Mac.

## Installing on Mac
This is the how I installed Raspbian from my Mac laptop. 

1. Insert the flash card and identify which disk it is on your system.
	```
	~$ diskutil list
	[truncated output]
	/dev/disk3 (internal, physical):
	   #:                       TYPE NAME                    SIZE       IDENTIFIER
	   0:     FDisk_partition_scheme                        *8.0 GB     disk3
	   1:             Windows_FAT_16 NO NAME                 21.0 MB    disk3s1
	   2:                      Linux                         188.7 MB   disk3s2
	   3:                      Linux                         7.7 GB     disk3s3
	```
2. Unmount the SD card:
	```
	~$ diskutil unmountDisk /dev/disk3
	Unmount of all volumes on disk3 was successful
	```
3. Now burn the image to the SD card.  This may take a while and there is no output, however you can press Ctrl-T to check the status and make sure that it's progressing.
	```
	~$ sudo dd bs=1m if=2017-04-10-raspbian-jessie-lite.img of=/dev/disk3

	[Insert long silence here]

	1237+1 records in
	1237+1 records out
	1297862656 bytes transferred in 1051.910555 secs (1233815 bytes/sec)
	```
	As I said, there is no output, by periodically pressing Ctrl-T you will get a status such as this:
	```
	load: 4.21  cmd: dd 42016 uninterruptible 0.00u 0.03s
	3+0 records in
	2+0 records out
	2097152 bytes transferred in 6.629309 secs (316345 bytes/sec)
	```

# Configure SD card for headless boot
The following will allow your system to automatically join your Wifi, along with enabling SSH which is off by default due to security concerns in the day of IoT.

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
        sudo apt-get -y install git-core \
            python-dev python-pip python-setuptools \
            avahi-daemon
        ```
9. Clone the Tent-Controller repo:
	```shell
	git clone https://github.com/mo-dgc/Tent-Controller.git
	```
10. Run the installer:
	```shell
	~$ cd Tent-Controller
	~/Tent-Controller$ ./install/install.sh
	```
