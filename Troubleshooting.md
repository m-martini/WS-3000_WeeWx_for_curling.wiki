Here are some troubleshooting things I have done with weewx

## Web pages fail to update
Nov. 2021, after an extended power outage at home, weewx on my Raspberry Pi connected to my Davis Vantage weather station gets stuck on Nov. 29, 2021, the time when the power came back on after 2.5 days of being out.

Things tried that **didn't** work:
* refresh the browser - maybe it was showing me old cached stuff
* reboot the RPi
* restart weewx
* from here:  https://www.weewx.com/docs/utilities.htm#wee_database_utility
    * `wee_database --rebuild-daily` 

Having seen this in the syslog:
```
Nov 13 17:40:17 weather weewx[20181] DEBUG weewx.drivers.vantage: DMPAFT complete: page timestamp 2021-10-27 03:20:00 EDT (1635319200) less than final timestamp 2021-10-29 13:00:00 EDT (1635526800
```


Following this:
https://github.com/weewx/weewx/wiki/Troubleshooting-the-Davis-Vantage-station

And this:
https://github.com/weewx/weewx/wiki/Troubleshooting-the-Davis-Vantage-station#davis-cp2101-converter-problems

Stop weewx

I have unplugged the console and removed the batteries.
Batteries are at 1.53 VDC

Restart Davis, wait until data received from outside.

Start weewx.

Getting loop errors:
Nov 13 19:02:54 weather weewx[20352] ERROR weewx.drivers.vantage: LOOP try #3; error: Expected to read 99 chars; got 0 instead

And still getting 
Nov 14 00:00:22 weather weewx[20352] DEBUG weewx.drivers.vantage: DMPAFT complete: page timestamp 2021-10-27 03:20:00 EDT (1635319200) less than final timestamp 2021-10-29 13:00:00 EDT (1635526800)

So try #2,
sudo /etc/init.d/weewx stop
wee_device --dump
 wee_device --clear-memory
sudo /etc/init.d/weewx start

This fixed the problem.