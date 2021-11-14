Here are some troubleshooting things I have done with weewx

## Web pages fail to update from the Davis Vantage
Nov. 2021, after an extended power outage at home, weewx on my Raspberry Pi connected to my Davis Vantage weather station gets stuck on Nov. 29, 2021, the time when the power came back on after 2.5 days of being out.

Things tried that **didn't** work:
* refresh the browser - maybe it was showing me old cached stuff
* reboot the RPi
* restart weewx
* from here:  https://www.weewx.com/docs/utilities.htm#wee_database_utility
    * `wee_database --rebuild-daily` 
    * `wee_database --calc-missing`

Having seen this in the syslog:
```
Nov 13 17:40:17 weather weewx[20181] DEBUG weewx.drivers.vantage: DMPAFT complete: page timestamp 2021-10-27 03:20:00 EDT (1635319200) less than final timestamp 2021-10-29 13:00:00 EDT (1635526800
```
Following this:
https://github.com/weewx/weewx/wiki/Troubleshooting-the-Davis-Vantage-station

And this:
https://github.com/weewx/weewx/wiki/Troubleshooting-the-Davis-Vantage-station#davis-cp2101-converter-problems

I try option #1:

I stop weewx: `sudo /etc/init.d/weewx stop`

I unplug the console and removed the batteries.  Batteries are at 1.53 VDC.  after about 10 min, reinstall the batteries and plug back in.  Wait until data received from outside.

I start weewx: `sudo /etc/init.d/weewx start`, wait for about an hour for things to settle, and am still getting the time error:
`Nov 14 00:00:22 weather weewx[20352] DEBUG weewx.drivers.vantage: DMPAFT complete: page timestamp 2021-10-27 03:20:00 EDT (1635319200) less than final timestamp 2021-10-29 13:00:00 EDT (1635526800)`

So try option #2,
```
sudo /etc/init.d/weewx stop
wee_device --dump
wee_device --clear-memory
sudo /etc/init.d/weewx start
```
Which fixed the problem.