[Home](https://github.com/Xorfor/Domoticz-API/wiki) / Device

## Methods
| Method     | Description                             | Example
| :---       | :---                                    | :---
| __init__   | Initializes the Device class            | server = dom.Server()<br/># Existing device<br/>dev1 = dom.Device(server, 2)<br/>hw = dom.Hardware(server, type=15, name="Dummy")<br/>dev2 = dom.Device(server, hw, "Dummy Sensor", type=243, subtype=8)
| add        | Adds a device to the specified hardware | dev2.add()
| delete     | Deletes device from the hardware        | dev2.delete()
| exists     | Check whether devices exists            | if dev2.exists():<br/>    …
| hasBattery | Easy way to check for batteries         |
| isFavorite | Is device Favorite/on Dashboard         |
| update     | Update values of the Device             |

## Properties

## Updating devices
| Device/Sensor   | nvalue     | svalue     | Example
| :---            | :---       | :---       | :--- 
| Temperature     | 0          | TEMP       | dev.update(0, 20.3)
| Humidity        | HUM        | HUM_STAT   | dev.update(45, 2)
| Barometer       | BAR        | BAR_FOR    | dev.update(1020, 3)