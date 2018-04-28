[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Server

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the Server class                 | server = dom.Server(address="192.168.0.13")
| logmessage | This adds a log message to the system        | server.logmessage("Test")
| reboot     | Reboot system                                | server.reboot()
| shutdown   | Shutdown system                              | server.shutdown()

## Properties

| Property   | Description
| :---       | :---
| address    | To get or set the IP-address or hostname of your Domoticz installation.<br/>Default = localhost.
| port       | To get or set  the port number of your Domoticz installation, this is optional.<br/>Default = 8080.
| status     | Gives the the status of the latest call returned by Domoticz.

## Examples

Create test_server.py

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import domoticz_api as dom


def main():
    server = dom.Server(address="192.168.0.13")
    print(server)


if __name__ == "__main__":
    main()
```

and run


```
$ python3 test_server.py
Server
  address: 192.168.0.13
  port: 8080
    AstrTwilightEnd: 23:22
    AstrTwilightStart: 03:56
    CivTwilightEnd: 21:35
    CivTwilightStart: 05:44
    DayLength: 14:35
    NautTwilightEnd: 22:23
    NautTwilightStart: 04:55
    SunAtSouth: 13:05
    Sunrise: 06:22
    Sunset: 20:57
```