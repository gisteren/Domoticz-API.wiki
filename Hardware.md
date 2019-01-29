* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method             | Description                                  | Example
| :---               | :---                                         | :---
| **\_\_init__**     | Initializes the Hardware class               | `hw1 = dom.Hardware(server, idx="180")`
| **\_\_str__**      | A string representation of the Hardware object in the format "Hardware( _server_, _idx_: _name_, _hardwaretype_)" | eg. `Hardware(Server("localhost", "8080"), 5: "Test Hardware", 15)` 
| **add**            | This adds hardware to the Domoticz server    | `hw.add()`
| **add_virtual**    | Adds Dummy device. Same as add with Type=15  | `hw.add_virtual()`
| **delete**         | Deletes the hardware from Domoticz           | `hw.delete()
| **exists**         | Check whether the hardware exists            | `if hw.exists(): ...`
| **isDummy**        | Returns True is hardware is Dummy            | `if hw.isDummy(): ...`
| **isPythonPlugin** | Returns True if hardware is a Python plugin  | `if hw.isPythonPlugin(): ...`
 
## Properties

| Property              | Set   | Description
| :---                  | :---: | :---
| **address**           |  ✔️  | Address
| **datatimeout**       |  ✔️  | Value for datatimeout
| **enabled**           |  ✔️  | Enabled
| **extra**             |  ✔️  | Value for extra
| **idx**               |       | Unique id from the hardware
| **mode1**             |  ✔️  | Mode1
| **mode2**             |  ✔️  | Mode2
| **mode3**             |  ✔️  | Mode3
| **mode4**             |  ✔️  | Mode4
| **mode5**             |  ✔️  | Mode5
| **mode6**             |  ✔️  | Mode6
| **name**              |  ✔️  | Name of the hardware
| **password**          |  ✔️  | Password
| **port**              |  ✔️  | Port
| **serialport**        |  ✔️  | Serialport
| **server**            |  ✔️  | The [Server](./Server) class for this hardware
| **type** (*)          |  ✔️  | Hardwaretype
| **type_description**  |      | The description as listed in the Domoticz GUI. Only available when a Device is added!
| **username**          |  ✔️  | Username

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