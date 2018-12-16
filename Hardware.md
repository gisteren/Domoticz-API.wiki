* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| \_\_init__     | Initializes the Hardware class               | hw = dom.Hardware(server, idx="180")<br/>hw = dom.Hardware(server, Type=15, Port=1, Name="Sensors1", Enabled="true")
| add            | This adds hardware to the system             | hw.add()
| add_virtual    | Adds Dummy device. Same as add with Type=15  | hw.add_virtual()
| exists         | Check whether the hardware exists            | if hw.exists():<br/>&nbsp;&nbsp;&nbsp;&nbsp;…
| delete         | Deletes the hardware from Domoticz           | hw.delete()
| isDummy        | Returns True is hardware is Dummy            |
| isPythonPlugin | Returns true if hardware is a Python plugin  |
| update         | Update the hardware in Domoticz              | hw.update()
 
## Properties

| Property          | Set | Description
| :---              |     | :---
| address           | ✔️ | To get or set an address.
| datatimeout       | ✔️ | To get or set the value for datatimeout.
| enabled           | ✔️ | To get or set the value for enabled.
| extra             | ✔️ | To get or set the value for extra.
| idx               |    | Unique id from the hardware
| mode1             | ✔️ | To get or set the value for mode1.            
| mode2             | ✔️ | To get or set the value for mode2.
| mode3             | ✔️ | To get or set the value for mode3.
| mode4             | ✔️ | To get or set the value for mode4.
| mode5             | ✔️ | To get or set the value for mode5.
| mode6             | ✔️ | To get or set the value for mode6.
| name              | ✔️ | To get or set the value for name.
| password          | ✔️ | To get or set the value for password.
| port              | ✔️ | To get or set the value for port.
| serialport        | ✔️ | To get or set the value for serialport.
| server            | ✔️ | To get or set the [Server](./Server) class for this hardware.
| type (*)          | ✔️ | To get or set the value for type.
| type_description  |    | To get the Hardware Type as listed in the Domoticz GUI. Only available when a Device is added!
| username          | ✔️ |To get or set the value for username.

(*) For `type` look at [_eHardwareTypes](https://github.com/domoticz/domoticz/blob/development/main/RFXNames.h).

## Examples

### Script
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    server = dom.Server()
    # hw1 = dom.Hardware(server, "180")
    hw1 = dom.Hardware(server, idx="18")
    print(hw1)
    print("{}: {} {}".format(hw1.name, hw1.api_status, hw1.api_title))
    if hw1.exists():
        print("Name = " + str(hw1.name))
    else:
        print("Hardware " + hw1.idx + " doesn't exists")

    hw2 = dom.Hardware(server, Type=15, Port=1, Name="Sensors 1", Enabled="true")
    hw2.add()
    print(hw2)
    print("{}: {} - {}".format(hw2.name, hw2.api_status, hw2.api_title))
    hw2.name = "Sensors 2"
    hw2.update()
    print("{}: {} - {}".format(hw2.name, hw2.api_status, hw2.api_title))
    hw2.delete()
    print(hw2)
    print("{}: {} - {}".format(hw2.name, hw2.api_status, hw2.api_title))
    hw2.address = "10.10.0.10"
    hw2.serialport = "1234"
    hw2.add()
    print(hw2)
    print("{}: {} - {}".format(hw2.name, hw2.api_status, hw2.api_title))


if __name__ == "__main__":
    main()
```
### Output
```
$ python3 test_hardware.py
Hardware(Server("127.0.0.1", "8080"), "18", "Pi-hole")
Pi-hole: OK Hardware
Name = Pi-hole
Hardware(Server("127.0.0.1", "8080"), "27", "Sensors 1")
Sensors 1: OK - Hardware
Sensors 2: OK - UpdateHardware
Hardware(Server("127.0.0.1", "8080"), "None", "Sensors 2")
Sensors 2: OK - DeleteHardware
Hardware(Server("127.0.0.1", "8080"), "27", "Sensors 2")
Sensors 2: OK - Hardware
```