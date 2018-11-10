* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods
| Method        | Description                              | Example
| :---          | :---                                     | :---
| __init__      | Initializes the Device class             | server = dom.Server()<br/># Existing device<br/>dev1 = dom.Device(server, 2)<br/>hw = dom.Hardware(server, type=15, name="Dummy")<br/>dev2 = dom.Device(server, hw, "Dummy Sensor", type=243, subtype=8)
| add           | Adds a device to the specified hardware  | dev.add()
| delete        | Deletes device from the hardware         | dev.delete()
| exists        | Check whether devices exists             | if dev.exists():<br/>    …
| hasBattery    | Easy way to check for batteries          | if dev.hasBattery():<br/>    …
| isDimmer      | Returns True/False if device is a dimmer | if dev.isDimmer():<br/>    …
| isFavorite    | Is device Favorite/on Dashboard          | if dev.isFavorite():<br/>    …
| isSwitch      | Is device a switch?                      | if dev.isSwitch():<br/>    …
| isThermometer | Is device a thermometer?                 | if dev.isThermometer():<br/>    … 
| isHygrometer  | Is device is a hygrometer?               | if dev.isHygrometer():<br/>    …  
| switch        | Put On, Off, or Toggle a switch          | dev.switch(dev.switchToggle) **[_(m1)_](#methodnotes)** 
| update        | Update values of the Device              | dev.update(nvalue=0, svalue="2.1") **[_(m2)_](#methodnotes)**

#### Method notes
**_(m1)_** Used switchOn, switchOff or switchToggle

**_(m2)_** Updating devices

| Device/Sensor                      | nvalue     | svalue                                  | Example
| :---                               | :---       | :---                                    | :--- 
| Alert sensor                       | LEVEL      | TEXT                                    |
| Barometer                          | BAR        | BAR_FOR                                 | dev.update(1020, "3")
| Counter                            |            | COUNTER                                 |
| Custom sensor                      | 0          | VALUE                                   |
| Distance                           | 0          | DISTANCE                                |
| Electricity (instant and counter)  | 0          | POWER;ENERGY                            |
| Electricity Current/Ampere 3 Phase | 0          | Ampere_1;=Ampere_2;=Ampere_3;           |
| Electricity P1 smart meter         | 0          | USAGE1;USAGE2;RETURN1;RETURN2;CONS;PROD |
| Gas                                | 0          | USAGE                                   |
| Humidity                           | HUM        | HUM_STAT                                | dev.update(45, "2")
| Lux                                |            | LUX                                     |
| Moisture (Soil)                    | MOISTURE   |                                         |
| Percentage                         | 0          | PERCENTAGE                              |
| Pressure                           | 0          | BAR                                     |
| Rain                               | 0          | RAINRATE;RAINCOUNTER                    |
| Temperature                        | 0          | TEMP                                    | dev.update(0, "20.3")
| Temperature/humidity               | 0          | TEMP;HUM;HUM_STAT                       |  
| Temperature/humidity/barometer     | 0          | TEMP;HUM;HUM_STAT;BAR;BAR_FOR           |
| Temperature/barometer              | 0          | TEMP;BAR;BAR_FOR;ALTITUDE               |
| Text                               | 0          | TEXT                                    |
| UV                                 | 0          | UV;TEMP                                 |
| Visibility                         | 0          | VISIBILITY                              |
| Voltage                            | 0          | VOLTAGE                                 |
| Wind                               | 0          | BEARING;DIRECTION;WS;WG;TEMP;CHILL      | 

## Properties **[_(p1)_](#propertynotes)**
| Property          | Set                | Description
| :---              | :---               | :---
| addjmulti         |                    |
| addjmulti2        |                    |
| addjvalue         |                    |
| addjvalue2        |                    |
| barometer         |                    |
| batterylevel      |                    |
| cameraidx         |                    |
| chill             |                    |
| color             | :heavy_check_mark: | Color settings for a switch (light)
| counter           |                    |
| counterdeliv      |                    |
| counterdelivtoday |                    |
| countertoday      |                    |
| current           |                    |
| customimage       |                    |
| data              |                    |
| description       |                    |
| dimmertype        |                    |
| favorite          | :heavy_check_mark: | To add or remove a device from Dashboard
| hardware          |                    | Hardware class     
| havedimmer        |                    |
| havegroupcmd      |                    |
| havetimeout       |                    |
| humidity          |                    |
| id                |                    |
| idx               |                    |
| image             |                    |
| internalstate     |                    |
| issubdevice       |                    |
| lastupdate        |                    |
| level             | :heavy_check_mark: |
| levelint          |                    |
| maxdimlevel       |                    |
| name              | :heavy_check_mark: | To get or set the name of the device.
| notifications     |                    |
| planid            |                    | (Room) [Plan](./Plan) idx.
| planids           |                    |
| protected         |                    |
| sensortype        |                    |
| sensorunit        |                    |
| server            | :heavy_check_mark: | To get or set the [Server](./Server) class for this hardware.
| shownotifications |                    |
| signallevel       |                    |
| subtype           |                    |
| temp              |                    |
| timers            |                    |
| title             |                    |
| type              |                    |
| typeimg           |                    |
| unit              |                    |
| used              | :heavy_check_mark: | To add or remove a device from the tabs
| voltage           |                    |
| xoffset           |                    |
| yoffset           |                    |

#### Property notes
**_(p1)_** This list may be not complete!!!

## Examples

### Script

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom
from datetime import datetime

def main():
    print("********************************************************************************")
    print("DomoticzAPI: test_device")
    print("********************************************************************************")
    server = dom.Server()

    print("\r")
    print("********************************************************************************")
    print("Non existing device")
    print("********************************************************************************")
    dev2 = dom.Device(server, name="xyz")
    print(dev2)
    if dev2.exists():
        print("Value: " + str(dev2.data))
    else:
        print("Device {} does not exist!!!".format(dev2.name))

    print("\r")
    print("********************************************************************************")
    print("Create new hardware")
    print("********************************************************************************")
    hw3 = dom.Hardware(server, type=15, name="Test Hardware")  # Dummy hardware
    hw3.add()
    print("{}: {} - {}".format(hw3, hw3.api_status, hw3.api_title))

    if hw3.exists():
        print("\r")
        print("********************************************************************************")
        print("Add device to new hardware")
        print("********************************************************************************")
        dev3 = dom.Device(server, hw3, "Test Device", type=244, subtype=73)  # Switch
        print("dev3.hardware: " + str(dev3.hardware))
        print("{}: {} - {}".format(dev3, dev3.api_status, dev3.api_title))

        dev3.add()
        print("{}: {} - {}".format(dev3, dev3.api_status, dev3.api_title))
        if dev3.exists():
            print("Switch successfully created")
            print("Status: {}".format(dev3.data))
            print("Switch device: {}".format(dev3.switchOn))
            dev3.updateSwitch(dev3.switchOn)
            print("Status: {}".format(dev3.data))
            print("Switch device: {}".format(dev3.switchOff))
            dev3.updateSwitch(dev3.switchOff)
            print("Status: {}".format(dev3.data))
            print("Switch device: {}".format(dev3.switchToggle))
            dev3.updateSwitch(dev3.switchToggle)
            print("Status: {}".format(dev3.data))
            print("Switch device: {}".format(dev3.switchSetLevel))
            print("Level: {}".format(dev3.level))
            dev3.level = 50
            print("Level: {}".format(dev3.level))
            print("Status: {}".format(dev3.data))
    # Cleanup test data
    hw3.delete()

if __name__ == "__main__":
    main()
```

### Output

```
$ python3 test_device.py
********************************************************************************
DomoticzAPI: test_device
********************************************************************************

********************************************************************************
Non existing device
********************************************************************************
Device(Server("127.0.0.1", "8080"), None: "xyz")
Device xyz does not exist!!!

********************************************************************************
Create new hardware
********************************************************************************
Hardware(Server("127.0.0.1", "8080"), 5: "Test Hardware", 15): OK - Hardware

********************************************************************************
Add device to new hardware
********************************************************************************
dev3.hardware: Hardware(Server("127.0.0.1", "8080"), 5: "Test Hardware", 15)
Device(Server("127.0.0.1", "8080"), None: "Test Device"): OK - Devices
Device(Server("127.0.0.1", "8080"), 3: "Test Device"): OK - Devices
Switch successfully created
Status: Off
Switch device: On
Status: On
Switch device: Off
Status: Off
Switch device: Toggle
Status: On
Switch device: Set Level
Level: 0
Level: 50
Status: Set Level: 50 %
```

