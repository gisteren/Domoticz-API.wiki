[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Server

## Methods

Method     | Description                                  | Example
:---       | :---                                         | :---
\_\_init__ | Initializes the Server class                 | server = dom.Server(address="192.168.0.13")
logmessage | This adds a log message to the system        | server.logmessage("Test")
reboot     | Reboot system                                | server.reboot()
shutdown   | Shutdown system                              | server.shutdown()

## Properties

Property          | Description
:---              | :---
address           | To get or set the IP-address or hostname of your Domoticz installation.<br/>Default = localhost.
astrtwilightend   | Astronomical twilight start time. Format %H:%M (*)
astrtwilightstart | Astronomical twilight end time. Format %H:%M (*)
daylength         | Day length in hh:mm:ss
civtwilightend    | Civil twilight end time. Format %H:%M (*)
civtwilightstart  | Civil twilight start time. Format %H:%M (*)
nauttwilightend   | Nautical twilight end time. Format %H:%M (*)
nauttwilightstart | Nautical twilight start time. Format %H:%M (*)
port              | To get or set  the port number of your Domoticz installation, this is optional.<br/>Default = 8080.
server            | Current date time on the Domoticz server. Format %Y-%m-%d %H:%M:%S (*)
status            | Gives the the status of the latest call returned by Domoticz.
sunatsouth        | Sun at south. Format %H:%M (*)
sunrise           | Sunrise time. Format %H:%M (*)
sunset            | Sunset time. Format %H:%M (*)

(*) These properties have also a *_dt equivalent, which returns a datetime object instead of a string.

## Examples

Create test_server.py

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom
from datetime import datetime

def main():
    server = dom.Server(address="192.168.0.13")
    print(server)
    print("Server = " + server.server)
    print("ServerDT = " + str(server.server_dt))
    print("Sunrise = " + server.sunrise)
    print("Sunset = " + server.sunset)
    print("SunsetDT = " + str(server.sunset_dt))
    print("Status = " + server.status)
    print("Title = " + server.title)
    server.logmessage("Test")
    print("Status = " + server.status)
    print("Title = " + server.title)

if __name__ == "__main__":
    main()
```

and run

```
$ python3 test_server.py
Server("192.168.0.13", "8080")
Server = 2018-05-01 21:11:57
ServerDT = 2018-05-01 21:11:57
Sunrise = 06:10
Sunset = 21:07
SunsetDT = 2018-05-01 21:07:00
Status = OK
Title = getSunRiseSet
Status = OK
Title = AddLogMessage
```