* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods
| Method             | Description                              | Example
| :---               | :---                                     | :---
| **__init__**       | Initializes the Device class             | server = dom.Server()<br/># Existing device<br/>dev1 = dom.Device(server, 2)<br/>hw = dom.Hardware(server, type=15, name="Dummy")<br/>dev2 = dom.Device(server, hw, "Dummy Sensor", type=243, subtype=8)
| **add**            | Adds a device to the specified hardware  | dev.add()
| **delete**         | Deletes device from the hardware         | dev.delete()
| **exists**         | Check whether devices exists             | if dev.exists():<br/>    …
| **has_battery**    | Easy way to check for batteries          | if dev.has_battery():<br/>    …
| **is_dimmer**      | Returns True/False if device is a dimmer | if dev.is_dimmer():<br/>    …
| **is_favorite**    | Is device Favorite/on Dashboard          | if dev.is_favorite():<br/>    …
| **is_switch**      | Is device a switch?                      | if dev.is_switch():<br/>    …
| **is_thermometer** | Is device a thermometer?                 | if dev.is_thermometer():<br/>    … 
| **is_hygrometer**  | Is device is a hygrometer?               | if dev.is_hygrometer():<br/>    …  
| **switch**         | Put On, Off, or Toggle a switch          | dev.switch(dev.switchToggle) **[_(m1)_](#methodnotes)** 
| **update**         | Update values of the Device              | dev.update(nvalue=0, svalue="2.1") **[_(m2)_](#methodnotes)**

#### Method notes
**_(m1)_** Used switchOn, switchOff or switchToggle

**_(m2)_** Updating devices

| Device/Sensor                          | nvalue     | svalue                                  | Example
| :---                                   | :---       | :---                                    | :--- 
| **Alert sensor**                       | LEVEL      | TEXT                                    |
| **Barometer**                          | BAR        | BAR_FOR                                 | dev.update(1020, "3")
| **Counter**                            |            | COUNTER                                 |
| **Custom sensor**                      | 0          | VALUE                                   |
| **Distance**                           | 0          | DISTANCE                                |
| **Electricity (instant and counter)**  | 0          | POWER;ENERGY                            |
| **Electricity Current/Ampere 3 Phase** | 0          | Ampere_1;=Ampere_2;=Ampere_3;           |
| **Electricity P1 smart meter**         | 0          | USAGE1;USAGE2;RETURN1;RETURN2;CONS;PROD |
| **Gas**                                | 0          | USAGE                                   |
| **Humidity**                           | HUM        | HUM_STAT                                | dev.update(45, "2")
| **Lux**                                |            | LUX                                     |
| **Moisture (Soil)**                    | MOISTURE   |                                         |
| **Percentage**                         | 0          | PERCENTAGE                              |
| **Pressure**                           | 0          | BAR                                     |
| **Rain**                               | 0          | RAINRATE;RAINCOUNTER                    |
| **Temperature**                        | 0          | TEMP                                    | dev.update(0, "20.3")
| **Temperature/humidity**               | 0          | TEMP;HUM;HUM_STAT                       |  
| **Temperature/humidity/barometer**     | 0          | TEMP;HUM;HUM_STAT;BAR;BAR_FOR           |
| **Temperature/barometer**              | 0          | TEMP;BAR;BAR_FOR;ALTITUDE               |
| **Text**                               | 0          | TEXT                                    |
| **UV**                                 | 0          | UV;TEMP                                 |
| **Visibility**                         | 0          | VISIBILITY                              |
| **Voltage**                            | 0          | VOLTAGE                                 |
| **Wind**                               | 0          | BEARING;DIRECTION;WS;WG;TEMP;CHILL      | 

## Properties **[_(p1)_](#propertynotes)**

| Property              | Set   | Description
| :---                  | :---: | :---
| **addjmulti**         |       |
| **addjmulti2**        |       |
| **addjvalue**         |       |
| **addjvalue2**        |       |
| **barometer**         |       |
| **batterylevel**      |       |
| **cameraidx**         |       |
| **chill**             |       |
| **color**             |  ✔️  | [Color](./Color) class with settings for a switch (light)
| **counter**           |       |
| **counterdeliv**      |       |
| **counterdelivtoday** |       |
| **countertoday**      |       |
| **current**           |       |
| **customimage**       |       |
| **data**              |       |
| **description**       |       |
| **dimmertype**        |       |
| **favorite**          |  ✔️  | To add or remove a device from Dashboard
| **hardware**          |       | [Hardware](./Hardware) class     
| **havedimmer**        |       |
| **havegroupcmd**      |       |
| **havetimeout**       |       |
| **hidden**            |  ✔️  | To (un)hide device
| **humidity**          |       |
| **id**                |       |
| **idx**               |       | Unique identifier for this device
| **image**             |       |
| **internalstate**     |       |
| **issubdevice**       |       |
| **lastupdate**        |       |
| **level**             |  ✔️  |
| **levelint**          |       |
| **maxdimlevel**       |       |
| **name**              |  ✔️  | To get or set the name of the device.
| **notifications**     |       |
| **planid**            |       | [RoomPlan](./RoomPlan) idx.
| **planids**           |       |
| **protected**         |       |
| **sensortype**        |       |
| **sensorunit**        |       |
| **server**            |  ✔️  | To get or set the [Server](./Server) class for this hardware.
| **shownotifications** |       |
| **signallevel**       |       |
| **subtype**           |       |
| **temp**              |       |
| **timers**            |       |
| **title**             |       |
| **type**              |       |
| **typeimg**           |       |
| **unit**              |       |
| **used**              |  ✔️  | To add or remove a device from the tabs
| **voltage**           |       |
| **xoffset**           |       |
| **yoffset**           |       |   

#### Property notes
**_(p1)_** This list may be not complete!!!

## Example

### Script

Script used here can be found at [test_device.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_device.py)

### Output

```pypylog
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

