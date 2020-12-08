Welcome to the Python Domoticz-API Wiki.

* Do you want to write Python scripts like in DzVents?
* Do you want to access devices from different Domoticz servers?
* Do you want to access User Variables, Translations, Settings, etc?

Then this Domoticz API will help you!

The goal of this project is to have access to other Domoticz servers, devices, user variables, translations, send notifications, etc. in Domoticz Python plugins or Python scripts.
This API uses the interfaces as defined at [Domoticz API/JSON URL's](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s) (except for the translations and settings).
This API also gives you a more consistent interface to Domoticz then offered the by API/JSON url's. 

## Advantages
| Function                            | DomoticzAPI | Domoticz Plugin | DzVents
| :---                                | :---:       | :---:           | :---:
| Access to multiple Domoticz servers | ✔️          | ➖             | ➖
| Access to User Variables            | ✔️          | ➖             | ✔️
| Access to Room Plans                | ✔️          | ➖             | ➖
| Access to Sun Set/Rise values       | ✔️          | ➖             | ✔️ 
| Access to translations              | ✔️          | ➖             | ➖
| Create new hardware                 | ✔️          | ✔️             | ➖
| Create new devices                  | ✔️          | ✔️             | ➖
| Use User Variables                  | ✔️          | ➖             | ✔️
| Use Timers                          | ✔️          | ➖             | ✔️
| Use Scene/Group                     | ✔️          | ➖             | ✔️
| Use Notifications                   | ✔️          | ➖             | ✔️
| Use Settings                        | ✔️          | ➖             | ➖

## Common methods
The following methods are used in the classes Hardware, Device, RoomPlan, Scene, User and UserVariable:

| Method     | Description
| :---       | :---
| **add**    | Will add [Hardware](./Hardware), [Device](./Device), [RoomPlan](./RoomPlan), [Scene](./Scene-(Group)),  [User](./User) or [UserVariable](./UserVariable) to Domoticz.
| **delete** | Delete [Hardware](./Hardware), [Device ](./Device), [RoomPlan](./RoomPlan), [Scene](./Scene-(Group)), [User](./User) or [UserVariable](./UserVariable) in Domoticz
| **exists** | Will check whether the [Server](./Server), [Hardware](./Hardware), [Device ](./Device), [RoomPlan](./RoomPlan), [Scene](./Scene-(Group)), [User](./User) or [UserVariable](./UserVariable) already exists in Domoticz.