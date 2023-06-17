Welcome!

These are my notes on how I got WeeWx and a third party driver adapted to monitor ice shed conditions at the [Cape Cod Curling Club](https://capecodcurling.org/) from home.  Weewx is a wonderful package that will ingest data from a variety of weather stations, prepare reports for html, upload the data to various web services and more.

Many thanks to the author(s) of the [WS3000 driver](https://github.com/hublol/WS-3000_WeeWx) and for [weewx](https://github.com/weewx/weewx).

The part list:
* [Ambient Weather WS-3000-X5 Wireless Thermo-Hygrometer with Logging, Graphing, Alarming, Radio Controlled Clock with 5 Remote Sensors](https://www.ambientweather.com/amws3000x5.html)
* a [Raspberry Pi Zero W starter kit](https://www.adafruit.com/product/3411), and don't worry, you don't need to solder in the headers, the kits just gives you all you need at a nice price point.
* a micro SD card, 32 GB would be good, you want [speed class 10](https://www.tomshardware.com/best-picks/raspberry-pi-microsd-cards) (fast)
* a USB hub [with ethernet](https://www.adafruit.com/product/2992) and an ethernet cable.  One cannot always rely on wireless.
* a monitor with HDMI input and cable, USB keyboard and USB mouse

Take the Raspberry Pi Zero W.  If you do not know Linux or anything about Raspberry Pis, stop here and go learn.  This is a good resource:  https://www.raspberrypi.org/help/
1. Write a microSD card with RPi OS 32 bit, which is a variant of Debian.  For this I used the 
[Raspberry Pi imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/)

2. Plug the card into your Pi and boot it with the monitor, keyboard and mouse (unless you manage to go headless, see below).  Open a terminal.

3. Update things, execute:
   - `sudo apt-get update`
   - `sudo apt-get upgrade`

3. Install some prerequisites with `sudo apt-get install packages`, where "_packages_" are:
   - nginx, a low impact web server (others may prefer apache2)
   - python-config-obj (or python-configobj?), python-cheetah, python-serial, python-usb, python-pil, sqlite
   - ntp because the clock on the ws3000 is not reliable
   - a shutdown and startup switch.  A short [breadboarding wire](https://www.adafruit.com/product/153) will work if you have a steady hand.  This is the only reason to solder something to the board.  A jumper on GPIO 5&6 (pin 1 is at the uSD card end) with do an organized shutdown if you need to.  See: https://www.sensorsiot.org/raspberry-pi-tricks/

4. Install weewx
   - per the weewx installation [instructions](http://weewx.com/docs/debian.htm), and when you are to select the weather station, choose "simulator", which will allow us to test the software by itself.
   - check to see if things are in order
     - see if weewx service is running with `service --status-all`
     - were any web pages created?  Do `ls /var/www/html/weewx` on the Pi or, the raspberry pi will appear on your network under the name "raspberrypi".  You can try `http://raspberrypi/weewx` on another computer.  If that doesn't work, identify the Pi's IP address with the `ifconfig` command, and try `http://###.###.###.###/weewx`
     - monitor the system log with `sudo tail -f /var/log/syslog`

5. Install the driver for the WS3000, from my gitub site https://github.com/m-martini/WS-3000_WeeWx, with the following changes:
   - Note that I had to fix the original code to get it to work, removing some random strings inserted in the python code.  I also had to change some things to work with the 8 sensors we had for our WS3000.  The original driver is [here](https://github.com/hublol/WS-3000_WeeWx).  I also deviate a little bit from the install procedure as follows:
     - use nginx instead of apache2
     - use the other python packages in step 3 above, some supersede those recommended in the ws3000 driver installation.
     - the directory structure in the installation instructions may be different on your Pi, for me they are:
         - the weewx utilities are in `/usr/share/weewx`
         - the extensions go into `/usr/share/weewx/user`

6. Modify the "skins" (the html code) to accommodate the 8 sensors: 
   - My version is here:  https://github.com/m-martini/WS-3000_WeeWx/tree/master/CurlingSkinFromSeasons
   - the skins directory on the Pi is here: `/etc/weewx/skins`
   - read the [weewx customization guide](http://www.weewx.com/docs/customizing.htm)
   - to see your changes for longer time periods, run wee_reports to regenerate all reports

7. It will be handy in the long run to be able to access the Pi from a command window, such as the windows cmd, once the Pi is installed at the ice facility.  So I set my Pi up to run headless on a wireless network via ssh:
   - give the Raspberry Pi a name, such as iceshed, in `/etc/hostname`
   - [enable ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md) on the Pi.  Another way to do this is to copy an empty file named "ssh" to the boot directory of the microSD card.
   - make sure your network credentials are known and in the right place, here are some good docs:
      - https://www.raspberrypi.org/documentation/configuration/wireless/headless.md
      - https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
      - to prioritize networks, add `priority=1` to the set up for the preferred network in `/etc/wpa_supplicant/wpa_supplicant.conf`.  If there are more than one network listed, then the preferred network should have the highest priority value.
      - Note that I was unable to connect to a hidden SSID
      - Note that once this was set up, from the internal network, I was able to get the web page by going to `http://iceshed/weewx/`, and I did not have to know the IP address of the Pi.

8. For our ice crew, the whole point of this project was to be able to see the status of the ice shed while NOT at the curling club.  So I export the database and html reports to an external ftp directory, this can be at your curling club's web server.  I wanted to do this securely and automatically, so I use sftp, which is part of ssh:
   - enable [sftp](https://www.raspberrypi.org/documentation/remote-access/ssh/sftp.md) to run securely when in a script:
      - set up a [key pair](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md) for the remote server, copy your key there or visa versa
      - make sure the directory structure is as expected on the Pi and the remote server.
   - automate the process with expect and cron
      - https://stackoverflow.com/questions/4857702/how-to-provide-password-to-a-command-that-prompts-for-one-in-bash
      - https://www.raspberrypi.org/documentation/linux/usage/cron.md
   - Include the database in your uploads:
      - the database is here:  `/var/lib/weewx/` 
      - the data base is SQLite, and you can look at it on windows with [DB browser for SQLite](https://sqlitebrowser.org/).  

9.  Maybe you don't have a router available to plug into or over wireless.  How can you fix something on the Pi?  Enable access using the console.
    - enable serial in `raspi-config`
    - use a console cable (USB to RS232 converter https://www.adafruit.com/product/954) on UART0
    - get a [terminal program](https://helpdeskgeek.com/free-tools-review/windows-7-8-10-hyperterminal/) to talk to the Pi over RS232
    - Note that I had a very old console cable from adafruit, and it was not compatible with windows.  Worked on linux!  For a terminal program I used gtkterm, 115200 baud, /dev/ttyUSB0, no flow control
    The cabling is as follows with an FTDI TTL-234X-3V3
```
    RPI pin                 FTDI
    GND   6 --------------- 1 black GND
                            2 brown CTS#
                            3 red +5V           
    UART0 Tx 8 ------------ 5 yellow RxD data in
    UART0 Rx 10 ----------- 4 orange TxD data out
                            6 green RTS#
```
10. Limit the growth of the system log - because one wants this to run unattended for a very long time.
    - use logrotate with the following added to `/etc/logrotate.conf`, add to crontab.
    ```
    "/var/log/syslog" {
        rotate 5
        weekly
        missingok
        notifempty
    }
    ```

XX. If you got this far - make a backup of your Raspberry Pi's microSD card and label it!
   - win32 disk imager (https://win32diskimager.org/) is a great tool for this and easier than dd, download at https://sourceforge.net/projects/win32diskimager/files/
   - how to:  https://www.crackedconsole.com/2019/03/17/backing-up-and-cloning-your-raspberry-pi-sd-card-in-windows/
   - for copying an SD card, yes, read only allocated partitions should be checked 

My TODO wish list 
   - Get rid of things on Pi that aren't needed to harden it, and reduce power
     - bluetooth
     - chrome

My command cheatsheet:
   - monitor the log files:  `tail -f /var/log/syslog`
   - monitor the weewx output on the Pi directly: `http://xxx.xxx.xxx.xxx/weewx`
   - start weewx `sudo /etc/init.d/weewx start` or also restart
   - to regenerate all the reports for all time `sudo wee_reports`, useful if you made some config changes

References:
- this thread made is possible for me to use weewx on the WS3000:  https://groups.google.com/g/weewx-user/c/qDe-El03C2k
- where to find things in a weewx installation cpied from here: http://www.weewx.com/docs/latest/usersguide.htm
<html><body>
<!--StartFragment-->

Role | Symbolic name | Nominal install location
-- | -- | --
WeeWX root directory | WEEWX_ROOT | /
Executables | BIN_ROOT | /usr/share/weewx/
Configuration directory | CONFIG_ROOT | /etc/weewx/
Skins and templates | SKIN_ROOT | /etc/weewx/skins/
SQLite databases | SQLITE_ROOT | /var/lib/weewx/
Web pages and images | HTML_ROOT | /var/www/html/weewx/
Documentation | DOC_ROOT | /usr/share/doc/weewx/
Examples | EXAMPLE_ROOT | /usr/share/doc/weewx/examples/
User directory |   | /usr/share/weewx/user
PID file |   | /var/run/weewx.pid
Log file |   | /var/log/syslog

<!--EndFragment-->
</body>
</html>
   

