[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Hardware

## Methods

Method     | Description                                  | Example
:---       | :---                                         | :---
\_\_init__ | Initializes the Hardwareclass                | hw = dom.Hardware(server, idx="180")<br/>hw = dom.Hardware(server, Type=15, Port=1, Name="Sensors1", Enabled="true")
add        | This adds hardware to the system             | hw.add()
exists     | Check whether the hardware exists            | if hw.exists(): ...
delete     | Deletes the hardware from Domoticz           | hw.delete()
update     | Update the hardware in Domoticz              | hw.update()

## Properties

Property          | Description
:---              | :---
address           | To get or set an address.<br/>Default = localhost.
datatimeout       | To get or set the value for datatimeout       
enabled           | To get or set the value for enabled           
extra             | To get or set the value for extra 
mode1             | To get or set the value for mode1             
mode2             | To get or set the value for mode2
mode3             | To get or set the value for mode3
mode4             | To get or set the value for mode4
mode5             | To get or set the value for mode5
mode6             | To get or set the value for mode6
name              | To get or set the value for name
password          | To get or set the value for password
port              | To get or set the value for port
serialport        | To get or set the value for serialport
type (*)          | To get or set the value for type
username          | To get or set the value for username

(*) For `type` look at [_eHardwareTypes](https://github.com/domoticz/domoticz/blob/development/main/RFXNames.h).

## Examples

### Script
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    server = dom.Server(address="192.168.0.13")
    hw1 = dom.Hardware(server, idx="18")
    print(hw1)
    print("{}: {} {}".format(hw1.name, hw1.api_status, hw1.api_title))
    if hw1.exists():
        print("Name = " + str(hw1.name))
    else:
        print("Hardware " + hw1.idx + " doesn't exists")

    hw2 = dom.Hardware(server, Type=15, Port=1, Name="Sensors1", Enabled="true")
    hw2.add()
    print(hw2)
    print("{}: {} {}".format(hw2.name, hw2.api_status, hw2.api_title))


if __name__ == "__main__":
    main()
```
### Output
```
$ python3 test_hardware.py
Hardware(Server("192.168.0.13", "8080"), "18", "Pi-hole")
Pi-hole: OK Hardware
Name = Pi-hole
Hardware(Server("192.168.0.13", "8080"), "None", "Sensors1")
Sensors1: ERR None
```