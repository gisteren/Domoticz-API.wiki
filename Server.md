This class is used to define the Domoticz server.

## Class

* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

### Constants

| Constant            | Value
| :---                | :---
| **DEFAULT_ADDRESS** | "localhost"
| **DEFAULT_PORT**    | "8080"

### Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| **\_\_init__** | Initializes the Server class                 | server = dom.Server()
| **logmessage** | This adds a log message to the system        | server.logmessage("Test")
| **reboot**     | Reboot system                                | server.reboot()
| **shutdown**   | Shutdown system                              | server.shutdown()

### Properties

| Property              | Set  | Description
| :---                  | :--- | :---
| **act_time**              || ???
| **address**               | ✔️ | IP-address or hostname of your Domoticz installation.<br/>Default = `DEFAULT_ADDRESS`
| **api**                   || [API](./API) class
| **astrtwilightend** (*)   || Astronomical twilight start time. Format %H:%M
| **astrtwilightstart** (*) || Astronomical twilight end time. Format %H:%M
| **build_time** (*)        ||  Date time of the current Domoticz software
| **daylength**             ||  Day length in hh:mm:ss
| **civtwilightend** (*)    ||  Civil twilight end time. Format %H:%M
| **civtwilightstart** (*)  ||  Civil twilight start time. Format %H:%M
| **domoticzupdateurl**     ||  Url used to update Domoticz
| **dzvents_version**       ||  Current dzVents version
| **hash**                  ||  Github hash of the current Domoticz version
| **haveupdate**            ||  Domoticz update available?
| **nauttwilightend** (*)   ||  Nautical twilight end time. Format %H:%M
| **nauttwilightstart** (*) ||  Nautical twilight start time. Format %H:%M
| **port**                  | ✔️ |  The port number of your Domoticz installation, this is optional.<br/>Default = `DEFAULT_PORT`
| **python_version**        || Description of the current Python version used by Domoticz
| **revision**              || Domoticz revision (?)
| **server** (*)            || Current date time on the Domoticz server. Format %Y-%m-%d %H:%M:%S
| **sunatsouth** (*)        || Sun at south. Format %H:%M
| **sunrise** (*)           || Sunrise time. Format %H:%M
| **sunset** (*)            || Sunset time. Format %H:%M
| **systemname**            || System name
| **version**               || Current Domoticz version

(*) These properties have also a `*_dt` (eg. `sunrise_dt`) equivalent, which returns a datetime object instead of a string.

### Examples

#### Script

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom
from datetime import datetime

def main():
    print("DomoticzAPI: {}\n".format(dom.version()))

    # server = dom.Server(address="192.168.0.13")
    server = dom.Server()
    print("{}: {} - {}".format(server, server.api_status, server.api_title))
    print("Domoticz version: " + server.version)
    print("Build time: " + str(server.build_time_dt))
    print("DomoticzUpdateURL: " + str(server.domoticzupdateurl))
    print("Update available: " + str(server.haveupdate))
    print("\nServer = " + server.servertime)
    print("ServerDT = " + str(server.servertime_dt))
    print("Sunrise = " + server.sunrise)
    print("Sunset = " + server.sunset)
    print("SunsetDT = " + str(server.sunset_dt))
    print("{}: {} - {}".format(server, server.api_status, server.api_title))
    server.logmessage("Test 1")
    print("querystring: {}".format(server.api_querystring))
    print("{}: {} - {}".format(server, server.api_status, server.api_title))

if __name__ == "__main__":
    main()
```

#### Output

```
$ python3 test_server.py
DomoticzAPI: 0.1.0

Server("127.0.0.1", "8080"): OK - getSunRiseSet
Domoticz version: 3.9483
Build time: 2018-05-24 11:42:36
DomoticzUpdateURL: http://www.domoticz.com/download.php?channel=beta&type=release&system=linux&machine=armv7l
Update available: False

Server = 2018-05-24 21:25:44
ServerDT = 2018-05-24 21:25:44
Sunrise = 05:33
Sunset = 21:43
SunsetDT = 2018-05-24 21:43:00
Server("127.0.0.1", "8080"): OK - getSunRiseSet
querystring: param=addlogmessage&message=Test%201
Server("127.0.0.1", "8080"): OK - AddLogMessage
```