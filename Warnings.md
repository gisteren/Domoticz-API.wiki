During writing this API, I found out that the [Domoticz API/JSON URL's](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s) (handled by [WebServer.cpp](https://github.com/domoticz/domoticz/blob/development/main/WebServer.cpp)) are not consequent. This page is to summarize these pitfalls for other developers.
* [Server](#server)
* [Setting](#setting)
* [Hardware](#hardware)
* [Device](#device)
* [Notification](#notification)
* [Unknown functionality](#unknown-functionality)
* [Other](#other)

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

## Setting
1. To set one setting, requires that you set ALL settings at once.
2. For the switches (checkboxes) in the Domotics tabs, so will get 0 or 1 (with `/json.htm?type=settings`) for **on** or **off**. However to set these settings you have to use **'on'** or do not send this value (= 'off').
Some key 
3. Some keys to get a setting are different to set this setting, eg.:

| set_value        | get_value
| :---             | :---
| checkforupdates  | UseAutoUpdate
| enableautobackup | UseAutoBackup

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

```JSON
{
   "ActTime" : 1527540034,
   "AstrTwilightEnd" : "00:00",
   "AstrTwilightStart" : "00:00",
   ⋯
   "Sunrise" : "05:29",
   "Sunset" : "21:49",
   "result" : [
      {
         "AddjMulti" : 1.0,
         "AddjMulti2" : 1.0,
         ⋯
         "HardwareID" : 2,
         "HardwareName" : "Dummy",
         "HardwareType" : "Dummy (Does nothing, use for virtual switches only)",
         "HardwareTypeVal" : 15,
         ⋯
```
But if you get `/json.htm?type=hardware` you will see:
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
where idx is a string! Information gotten in the Device values compared to the Hardware values:

| Hardware | Device          | Remarks
| :---     | :---            | :---
| idx      | HardwareID      | idx is a string, should be an integer like HardwareID
| name     | HardwareName    | The same, so not usefull to have it in the Device values
| -        | HardwareType    | The Hardware Type in the Domoticz GUI, should also be in Hardware
| Type     | HardwareTypeVal | The same, so not usefull to have it in the Device values

In this API, the next undocumented url is used:
```
type=command&param=resetsecuritystatus&idx=IDX&switchcmd=VALUE
```
## Notification
Subsystem `telegram` is not on the list in the Domoticz API Wiki.
It seems (according to the log) that notifications are send to `gcm`, `http` and `kodi`, also when they are disabled!!!

## Settings
Settings can be store with `storesettings.webem`. However this call is totally different from the other calls:

1. **ALL (!)** settings are send with this call
1. `on` settings has to be send with this call else they are switched off
1. `/json.htm?type=settings` gives for the `on` switches a `1` else `0`
1. Settings has to be send as data, not in the url
1. In `/json.htm?type=settings` you will find the keys `UseAutoUpdate` and `UseAutoBackup`, but in `storesettings.webem` you have tp use `checkforupdates` and `enableautobackup`.
1. `DisableDzVentsSystem` works in the opposite way, so `1` means **off**

## Unknown functionality
In the above example(s), the following values are not described in the Domoticz API Wiki:

| Class      | Attribute
| :---       | :---
| Hardware   | Extra
| Device     | ActTime
| Device     | Message, seems to be extra information when error occurs? Only for devices?

Above values are returned by the described URL's. Of course the undocumented URL's contain values with an unclear meaning.

## Other
In the response from the Domoticz API/JSON URL's, you will always see something like:
```json
{
   ⋯
   "status" : "OK",
   "title" : "getSunRiseSet"
}
```
### status
If an error occurs, most calls to the Domoticz API/JSON URL's returns `"status" : "ERR"`. However calls to eg. the Raspberry Pi GPIO will return `"status" : "ERROR"`! Or when you add an uservariable with a name which already exists you will get "Variable name already exists!" as status!

### message
Sometimes a call to a Domoticz API/JSON URL's returns a `message`, like `"message" : "Switch already exists!"`. This information can be found in the property `api_message`.

### Icons
```
/json.htm?type=custom_light_icons
```
returns
```json
{
   "result" : [
      {
         "description" : "Alarm",
         "idx" : 13,
         "imageSrc" : "Alarm",
         "text" : "Alarm"
      },
      {
         "description" : "Device that controls audio",
         "idx" : 5,
         "imageSrc" : "Amplifier",
         "text" : "Amplifier"
      },
      ⋯
      {
         "description" : "Water",
         "idx" : 11,
         "imageSrc" : "Water",
         "text" : "Water"
       }
   ],
   "status" : "OK"
}
```