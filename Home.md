Welcome to the Python Domoticz-API Wiki.

The goal of this project is to have access to other devices, user variables, send notifications, etc. in Domoticz Python plugins or scripts.
This API uses the interfaces as defined at [Domoticz API/JSON URL's](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s).
This API also gives you a more consistent interface to Domoticz then offered the by API/JSON url's. 

## Common methods
The following methods are used in the classes Hardware, Device, and UserVariable:

| Method     | Description
| :---       | :---
| add        | Will add Hardware, Device or User Variable to Domoticz.
| delete     | Delete Hardware, Device or User Variable in Domoticz
| exists     | Will check whether the Hardware, Device or User Variable already exists in Domoticz.
| update     | Update values from Hardware, Device or User Variable in Domoticz.

## Common properties
The following properties are available in all classes, like Server, Device, etc. The properties are added for debugging.

| Property              | Description
| :---                  | :---
| api_message           | Gives the message, sometimes returned by Domoticz.
| api_querystring       | Gives the latest call querystring used by this API to access Domoticz. Eg. "type=deletedevice&idx=29"
| api_status            | Gives the status of the latest call returned by Domoticz. Like "OK" or "ERR".
| api_title             | Gives the title of the latest call returned by Domoticz. Eg. "getSunRiseSet".


