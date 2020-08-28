Welcome!

Many thanks to the author(s) of the WS3000 driver (https://github.com/hublol/WS-3000_WeeWx) and for weewx (https://github.com/weewx/weewx).

These are my notes on how I got WeeWx and the driver adapted to monitor the Cape Cod Curling Club ice shed conditions.

Buy one of these:
https://www.ambientweather.com/amws3000x5.html
And a Raspberry Pi Zero W

Take the Raspberry Pi Zero W.
1. Write a microSD card with RPi OS 32 bit, which is a variant of Debian.  For this i used teh Raspberry Pi imager:  https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/

2. Plug the card into your Pi and boot it (you'll need a monitor, keyboard and mouse)

3. update things:
   `sudo apt-get update`
   `sudo apt-get upgrade`

3. Install some prerequisites with sudo apt-get install _packages_, where _packages_ are:
   - nginx, a low impact web server (others may prefer apache2)
   - python-config-obj, python-cheetah, python-serial, python-usb, python-pil, sqlite
   - ntp because the clock on the ws3000 is not reliable
   - a shutdown and startup switch - a jumper on gpio 5&6 (pin 1 is at the uSD card end) per https://www.sensorsiot.org/raspberry-pi-tricks/

4. next you will install weewx
   - install weewx per these instructions:  http://weewx.com/docs/debian.htm, and when you are to select the weather station, choose "simulator". 
   - check to see if things are in order
     - see if the web page comes up on another machine on your network at http://192.168.1.6/weewx (substitute the ip for your Raspberry Pi)
     - see if weewx service is running with `service --status-all`
     - monitor the system log with `sudo tail -f /var/log/syslog`

5. Install the driver for the ws3000 
   - the original is here: https://github.com/hublol/WS-3000_WeeWx, I had to deviate from the install proceedure a bit on some details, and I had to fix some random strings inserted in the code that caused it to fail:
     - use nginx instead of apache2
     - use the other python packages in step 3 above, some supersede those recommended in the ws3000 driver installation.
     - the weewx utilities are in /etc/weewx/scripts
     - the extensions still go into /usr/share/weewx/user

6. modify the "skins" for the 8 sensors: https://github.com/m-martini/WS-3000_WeeWx/tree/master/CurlingSkinFromSeasons
   - the skins directory is here: /etc/weewx/skins
   - if that's not enough, and you have to modify the python, it is here: /usr/share/weewx
   - still in beta, being tested at home
   - TODO get F and % on the plots (just shows one unit, whichever plot is listed last in weewx.conf)
   - to see your changes for longer time periods, run wee_reports to regenerate all reports

7. set the RPi up to run headless on a wireless network via ssh
   - give the Raspberry Pi a name, I used iceshed
   - enable ssh
      - https://www.raspberrypi.org/documentation/remote-access/ssh/README.md
   - make sure your network credentials are known in the right place
      - https://www.raspberrypi.org/documentation/configuration/wireless/headless.md
      - https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
      - to prioritize networks, add `priority=1` to the set up for the preferred network in `/etc/wpa_supplicant/wpa_supplicant.conf` 
      - Note that I was unable to connect to a hidden SSID
      - Note that once this was set up, from the internal network, I was able to get the web page by going to `http://iceshed/weewx/`

8. copy the database and reports to an external ftp directory 
   - enable sftp to run securely in a script:
      - set up a key pair for the remote server, copy your key there or visa versa
      - make sure the directory structure is the same (I'm not using mkdir in my script, so I add the font and NOAA directories so recursive (-r) works)
      - ssh-agent is necessary, and for that one need to ssh-add your keys to the agent.       At the shell prompt, run the following:
        ```
        eval "$(ssh-agent)" 
        ssh-add path-to-your-key-files
        ```
      - and - this still prompts for a password, when ever this is a new shell (e.g. in cron, so cron will fail) 
   - automate the process with expect and cron
      - https://stackoverflow.com/questions/4857702/how-to-provide-password-to-a-command-that-prompts-for-one-in-bash
      - https://www.raspberrypi.org/documentation/linux/usage/cron.md
   - the database is here:  `/var/lib/weewx/` and I have been uploading it with the web pages.  It's SQLite, and you can look at it with DB browser for SQLite: https://sqlitebrowser.org/

9.  Enable access using the console.
    - enable serial in raspi-config
    - use a console cable (USB to RS232 converter https://www.adafruit.com/product/954) on UART0
    - I had a very old console cable from adafruit, and it was not compatible with windows.  Worked on linux!  There for a terminal program I used gtkterm, 115200 baud, /dev/ttyUSB0, no flow control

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

11. TODO - Get rid of things on Pi that aren't needed, harden it, and reduce power
   - bluetooth
   - chrome

References:
- this thread made is possible for me to use weewx:  https://groups.google.com/g/weewx-user/c/qDe-El03C2k
   

