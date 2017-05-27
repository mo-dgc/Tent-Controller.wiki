# Grow Tent Management and Control System

## Installation

1. [Install GT:MCS](Installation)
2. Install anything you need for [ZeroConf](https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview) on your local machine

## Getting started
1. Log into your pi via SSH or console (depending on your setup).
2. Create the default database and generate a username and password for your admin account:
   ```shell
   ~ $ cd gtmcs
   ~/gtmcs $ bin/defaults.py
   Enter username for administrator account: admin
   Enter password for admin: [does not echo]
   Retype password: [does not echo]
   Created admin account.
   ~/gtmcs $
3. From a web browser you should now be able to login using ```http://[hostname].local/```
   <img src="https://github.com/mo-dgc/Tent-Controller/wiki/images/index.jpg" width="600px" alt="Login Screen" />
4. Log in using ```admin``` and the password you specified above in Step 4. You should be redirected to the overview page.
   <img src="https://github.com/mo-dgc/Tent-Controller/wiki/images/dashboard.jpg" width="600px" alt="Login Screen" />