During writing this API, I found out that the [Domoticz API/JSON URL's](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s) are not consequent. This page is to summarize these pitfalls for other developers.
* [Server](#server)
* [Hardware](#hardware)
* [Notification](#notification)
* [Unknown functionality](#unknown-functionality)
* [Undocumented URL's](#undocumented-urls)
## Server
Call `/json.htm?type=command&param=getSunRiseSet`. You will get something like:
```JSON
{
   "AstrTwilightEnd" : "00:00",
   "AstrTwilightStart" : "00:00",
   "CivTwilightEnd" : "22:33",
   "CivTwilightStart" : "04:44",
   "DayLength" : "16:18",
   "NautTwilightEnd" : "23:42",
   "NautTwilightStart" : "03:35",
   "ServerTime" : "2018-05-27 00:48:20",
   "SunAtSouth" : "13:05",
   "Sunrise" : "05:30",
   "Sunset" : "21:47",
   "status" : "OK",
   "title" : "getSunRiseSet"
}
```
As you can see most values do not include the date (like in `ServerTime`).

## Hardware
Add hardware of the type `Dummy` in Domoticz. The interface will ask you for:

| Prompt       | Value
| :---         | :---
| Enabled      | Leave it `enabled`
| Name         | Fill in `Dummy`
| Type         | Select `Dummy (Does nothing, use for virtual switches only)`
| Data Timeout | Leave it `Disabled`

Now call `/json.htm?type=hardware`. You will get something like:
```JSON
{
   "result" : [
      {
         "Address" : "",
         "DataTimeout" : 0,
         "Enabled" : "true",
         "Extra" : "",
         "Mode1" : 0,
         "Mode2" : 0,
         "Mode3" : 0,
         "Mode4" : 0,
         "Mode5" : 0,
         "Mode6" : 0,
         "Name" : "Dummy",
         "Password" : "",
         "Port" : 0,
         "SerialPort" : "",
         "Type" : 15,
         "Username" : "",
         "idx" : "2"
      }
   ],
   "status" : "OK",
   "title" : "Hardware"
}
```
The following name/values are remarkable:

| Name      | Comment
| :---      | :---
| Enabled   | Will have the string values `"true"` or `"false"` instead of the JSON boolean values `true` or `false`.
| Mode[n]   | These values are by default filled with `0`, not `null`! And you can also assign strings to these values!
| idx       | Is returned as a string value, but in fact it should be an integer.
| ...       | Also `Address`, `Password`, `Port`, `SerialPort` and `Username` have unexpected or incorrect default values. 

In fact only `DataTimeout`, `Extra`([?](#unknown-functionality)), and `Type` return the expected values.

## Device
Call `/json.htm?type=devices`, and you get something like:

```
{
   "ActTime" : 1527540034,
   "AstrTwilightEnd" : "00:00",
   "AstrTwilightStart" : "00:00",
   ...
   "Sunrise" : "05:29",
   "Sunset" : "21:49",
   "result" : [
      {
         "AddjMulti" : 1.0,
         "AddjMulti2" : 1.0,
         ...
         "HardwareID" : 2,
         "HardwareName" : "Dummy",
         "HardwareType" : "Dummy (Does nothing, use for virtual switches only)",
         "HardwareTypeVal" : 15,
         "HaveTimeout" : true,
         ...
```
As you can see, also some information about the hardware is give (only `HardwareID` should be enough). `HardwareID` is an integer and refers to the Hardware idx. But if you get `/json.htm?type=hardware` you will see:

```
{
   "result" : [
      {
         "Address" : "",
         "DataTimeout" : 0,
         "Enabled" : "true",
         "Extra" : "",
         "Mode1" : 0,
         "Mode2" : 0,
         "Mode3" : 0,
         "Mode4" : 0,
         "Mode5" : 0,
         "Mode6" : 0,
         "Name" : "Dummy",
         "Password" : "",
         "Port" : 0,
         "SerialPort" : "",
         "Type" : 15,
         "Username" : "",
         "idx" : "2"
      }
   ],
   "status" : "OK",
   "title" : "Hardware"
}
```
where idx is a string! Information gotten in the Device values compared to the Hardware values:

| Hardware | Device          | Remarks
| :---     | :---            | :---
| idx      | HardwareID      | idx is a string, should be an integer like HardwareID
| name     | HardwareName    | The same, so not usefull to have it in the Device values
| -        | HardwareType    | The Hardware Type in the Domoticz GUI, should also be in Hardware
| Type     | HardwareTypeVal | The same, so not usefull to have it in the Device values

## Notification
Subsystem `telegram` is not on the list in the Domoticz API Wiki.
It seems (according to the log) that notifications are send to `gcm`, `http` and `kodi`, also when they are disabled!!!

## Unknown functionality
In the above example(s), the following values are not described in the Domoticz API Wiki:

| Class      | Attribute
| :---       | :---
| Hardware   | Extra
| Device     | ActTime
| Device     | Message, seems to be extra information when error occurs? Only for devices?

Above values are returned by the described URL's. Of course the undocumented URL's contain values with an unclear meaning.   

## Undocumented url's 
The following url's are also used in this API but not documented by Domoticz:

### Server

#### /json.htm?type=command&param=checkforupdate
Used in **Server**
```JSON
{
   "DomoticzUpdateURL" : "http://www.domoticz.com/download.php?channel=beta&type=release&system=linux&machine=armv7l",
   "HaveUpdate" : false,
   "Revision" : 9501,
   "SystemName" : "linux",
   "status" : "OK",
   "statuscode" : 3,
   "title" : "CheckForUpdate"
}
```
#### /json.htm?type=command&param=getversion
Used in [**Server**](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/server.py)
```JSON
{
   "DomoticzUpdateURL" : "http://www.domoticz.com/download.php?channel=beta&type=release&system=linux&machine=armv7l",
   "HaveUpdate" : false,
   "Revision" : 9501,
   "SystemName" : "linux",
   "UseUpdate" : true,
   "build_time" : "2018-05-25 16:53:11",
   "dzvents_version" : "2.4.5",
   "hash" : "4eb1bc70",
   "python_version" : "3.5.3 (default, Jan 19 2017, 14:11:04) \n[GCC 6.3.0 20170124]",
   "status" : "OK",
   "title" : "GetVersion",
   "version" : "3.9501"
}
```
#### /json.htm?type=command&param=getconfig
**Not used in Server yet!!!**
```JSON
{
   "AllowWidgetOrdering" : true,
   "DashboardType" : 0,
   "DegreeDaysBaseTemperature" : 18.0,
   "FiveMinuteHistoryDays" : 1,
   "Latitude" : "52.411920",
   "Longitude" : "4.649440",
   "MobileType" : 0,
   "TempScale" : 1.0,
   "TempSign" : "C",
   "WindScale" : 1.0,
   "WindSign" : "m/s",
   "language" : "en",
   "result" : {
      "EnableTabCustom" : true,
      "EnableTabDashboard" : true,
      "EnableTabFloorplans" : false,
      "EnableTabLights" : true,
      "EnableTabProxy" : false,
      "EnableTabScenes" : true,
      "EnableTabTemp" : true,
      "EnableTabUtility" : true,
      "EnableTabWeather" : true,
      "ShowUpdatedEffect" : true
   },
   "status" : "OK",
   "title" : "GetConfig"
}
```
**Be aware that `Latitude` and `Longitude` are returned as string values!!!**<br/>
**`EnableTabCustom` and `EnableTabProxy`**???<br/>
**`EnableTabLights` == `Switches`** on the Setup > Settings > System # Active Menus page<br/>

#### /json.htm?type=command&param=getlanguage
**Not used in Server yet!!!**
```JSON
{
   "language" : "en",
   "status" : "OK",
   "title" : "GetLanguage"
}
```

### Hardware

#### /json.htm?type=command&param=deletehardware&idx=IDX
Used in [**Hardware**](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/hardware.py)
```JSON
{
   "status" : "OK",
   "title" : "DeleteHardware"
}
```
Will delete the specified hardware and related devices.
