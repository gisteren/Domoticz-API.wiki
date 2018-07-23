[Home](https://github.com/Xorfor/Domoticz-API/wiki) / Device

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
| update        | Update values of the Device              | dev.update(nvalue=0, svalue="2.1")

## Properties
| Property          | Description
| :---              | :---
| addjmulti         |
| addjmulti2        |
| addjvalue         |
| addjvalue2        |
| api_status        | The status ("OK" or "ERR") of the last API call for this device
| api_title         | The title returned by the last API call
| api_querystring   | The querystring from the last API call
| barometer         |
| batterylevel      |
| cameraidx         |
| customimage       |
| data              |
| description       |
| dimmertype        |
| favorite          | To add or remove a device from Dashboard
| hardware          | Hardware class 
| havedimmer        |
| havegroupcmd      |
| havetimeout       |
| humidity          |
| id                |
| idx               |
| image             |
| internalstate     |
| issubdevice       |
| lastupdate        |
| level             |
| levelint          |
| maxdimlevel       |
| name              | To get or set the name of the device
| notifications     |
| planid            |
| planids           |
| protected         |
| sensortype        |
| sensorunit        |
| server            | Server class
| shownotifications |
| signallevel       |
| subtype           |
| temp              |
| timers            |
| title             |
| type              |
| typeimg           |
| unit              |
| used              | To add or remove a device from the tabs
| voltage           |
| xoffset           |
| yoffset           |

## Updating devices
| Device/Sensor   | nvalue     | svalue     | Example
| :---            | :---       | :---       | :--- 
| Temperature     | 0          | TEMP       | dev.update(0, "20.3")
| Humidity        | HUM        | HUM_STAT   | dev.update(45, "2")
| Barometer       | BAR        | BAR_FOR    | dev.update(1020, "3")