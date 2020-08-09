Welcome!

Many thanks to the author(s) of the WS3000 driver.

These are my notes on how I got WeeWx and the driver adapted to monitor the Cape Cod Curling Club.

Buy one of these:
https://www.ambientweather.com/amws3000x5.html
And a Raspberry Pi Zero W

Take the Raspberry Pi Zero W.
1. Write a microSD card with RPi OS 32 bit, which is a variant of Debian.  For this i used teh Raspberry Pi imager:  https://github.com/m-martini/WS-3000_WeeWx.git

2. next you will install weewx and a special driver for the ws3000
   - install weewx per these instructions, and when you are to select the weather station, choose "simulator":  http://weewx.com/docs/debian.htm

References:
- this thread made is possible for me to use weewx:  https://groups.google.com/g/weewx-user/c/qDe-El03C2k
   

