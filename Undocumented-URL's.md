[Home](https://github.com/Xorfor/Domoticz-API/wiki) / Undocumented URL's

The some of the following url's are also used in this API, but not documented by Domoticz:

* [type=command&param=checkforupdate](#jsonhtmtypecommandparamcheckforupdate)
* [type=command&param=getversion](#jsonhtmtypecommandparamgetversion) (recently added in the API documentation)
* [type=command&param=getconfig](#jsonhtmtypecommandparamgetconfig)
* [type=command&param=getlanguage](#jsonhtmtypecommandparamgetlanguage)
* [type=notifications](#jsonhtmtypenotifications)
* [type=settings](#jsonhtmtypesettings)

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
Not used in Server yet!!!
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
Not used in Server yet!!!
```JSON
{
   "language" : "en",
   "status" : "OK",
   "title" : "GetLanguage"
}
```
#### /json.htm?type=settings
Not used. Already available (all?) in the standard Python plugin.
```JSON
{
   "AcceptNewHardware" : 1,
   "ActiveTimerPlan" : 0,
   "AllowWidgetOrdering" : 1,
   "AuthenticationMethod" : 0,
   "BatterLowLevel" : 10,
   "CM113DisplayType" : 0,
   "ClickatellAPI" : "",
   "ClickatellEnabled" : "",
   "ClickatellFrom" : "",
   "ClickatellPassword" : "",
   "ClickatellTo" : "",
   "ClickatellUser" : "",
   "CostEnergy" : "0.2149",
   "CostEnergyR1" : "0.0800",
   "CostEnergyR2" : "0.0800",
   "CostEnergyT2" : "0.2149",
   "CostGas" : "0.6218",
   "CostWater" : "1.6473",
   "DashboardType" : 0,
   "DegreeDaysBaseTemperature" : "18.0",
   "DisableDzVentsSystem" : 1,
   "DoorbellCommand" : 0,
   "DzVentsLogLevel" : 3,
   "ElectricVoltage" : 230,
   "EmailAsAttachment" : "",
   "EmailEnabled" : 1,
   "EmailFrom" : "",
   "EmailPassword" : "",
   "EmailPort" : 25,
   "EmailServer" : "",
   "EmailTo" : "",
   "EmailUsername" : "",
   "EnableEventScriptSystem" : 1,
   "EnableTabCustom" : 1,
   "EnableTabFloorplans" : 0,
   "EnableTabLights" : 1,
   "EnableTabScenes" : 1,
   "EnableTabTemp" : 1,
   "EnableTabUtility" : 1,
   "EnableTabWeather" : 1,
   "EnergyDivider" : 1000,
   "FloorplanActiveOpacity" : 25,
   "FloorplanAnimateZoom" : 1,
   "FloorplanFullscreenMode" : 0,
   "FloorplanInactiveOpacity" : 5,
   "FloorplanPopupDelay" : 750,
   "FloorplanRoomColour" : "Blue",
   "FloorplanShowSceneNames" : 1,
   "FloorplanShowSensorValues" : 1,
   "FloorplanShowSwitchValues" : 0,
   "GCMEnabled" : "",
   "GasDivider" : 100,
   "HTTPEnabled" : "",
   "HTTPField1" : "",
   "HTTPField2" : "",
   "HTTPField3" : "",
   "HTTPField4" : "",
   "HTTPPostContentType" : "YXBwbGljYXRpb24vanNvbg==",
   "HTTPPostData" : "",
   "HTTPPostHeaders" : "",
   "HTTPTo" : "",
   "HTTPURL" : "aHR0cHM6Ly93d3cuc29tZWdhdGV3YXkuY29tL3B1c2h1cmwucGhwP3VzZXJuYW1lPSNGSUVMRDEmcGFzc3dvcmQ9I0ZJRUxEMiZhcGlrZXk9I0ZJRUxEMyZmcm9tPSNGSUVMRDQmdG89I1RPJm1lc3NhZ2U9I01FU1NBR0U=",
   "HideDisabledHardwareSensors" : 1,
   "IFTTTAPI" : "",
   "IFTTTEnabled" : 0,
   "KodiEnabled" : "",
   "KodiIPAddress" : "224.0.0.1",
   "KodiPort" : 9777,
   "KodiTimeToLive" : 5,
   "Language" : "en",
   "LightHistoryDays" : 30,
   "LmsDuration" : 5,
   "LmsEnabled" : "",
   "LmsPlayerMac" : "",
   "Location" : {
      "Latitude" : "52.411920",
      "Longitude" : "4.649440"
   },
   "LogEventScriptTrigger" : 1,
   "MobileType" : 0,
   "MyDomoticzSubsystems" : 0,
   "MyDomoticzUserId" : "",
   "NMAAPI" : "",
   "NMAEnabled" : "",
   "NotificationSensorInterval" : 43200,
   "NotificationSwitchInterval" : 0,
   "ProtectionPassword" : "d41d8cd98f00b204e9800998ecf8427e",
   "ProwlAPI" : "",
   "ProwlEnabled" : "",
   "PushALotAPI" : "",
   "PushALotEnabled" : "",
   "PushbulletAPI" : "",
   "PushbulletEnabled" : "",
   "PushoverAPI" : "",
   "PushoverEnabled" : "",
   "PushoverUser" : "",
   "PushsaferAPI" : "",
   "PushsaferEnabled" : "",
   "PushsaferImage" : "",
   "RandomTimerFrame" : 15,
   "RaspCamParams" : "-w 800 -h 600 -t 1",
   "ReleaseChannel" : 1,
   "RemoteSharedPort" : 6144,
   "SecOnDelay" : 30,
   "SecPassword" : "d41d8cd98f00b204e9800998ecf8427e",
   "SendErrorsAsNotification" : 0,
   "SensorTimeout" : 60,
   "ShortLogDays" : 1,
   "ShortLogInterval" : 5,
   "ShowUpdateEffect" : 1,
   "SmartMeterType" : 0,
   "TelegramAPI" : "",
   "TelegramChat" : "",
   "TelegramEnabled" : "",
   "TempUnit" : 0,
   "Title" : "Domoticz",
   "UVCParams" : "-S80 -B128 -C128 -G80 -x800 -y600 -q100",
   "UseAutoBackup" : 1,
   "UseAutoUpdate" : 1,
   "UseEmailInNotifications" : 1,
   "WaterDivider" : 100,
   "WebLocalNetworks" : "127.0.0.*;192.168.0.*",
   "WebPassword" : "d8afef66ae4e850b306565e34333663e",
   "WebRemoteProxyIPs" : "",
   "WebTheme" : "default",
   "WebUserName" : "xxxxxxxxxx",
   "WeightUnit" : 0,
   "WindUnit" : 0,
   "cloudenabled" : true,
   "status" : "OK",
   "title" : "settings"
}
```
Differences between this call and Settings:

| API                      | Settings                      | Difference
| :---                     | :---                          | :---
| ...Enabled               | ...Enabled                    | true/false: ""/1 (API), "0"/"1" (Settings)
| other booleans           | other booleans                | true/false: ""/1 (API), "0"/"1" (Settings)
| real values              | real values                   | API gives 'real' value. Setting gives *1000!
| SendErrorsAsNotification | SendErrorNotifications        | 
|                          | TempAway                      |
|                          | ZWaveEnableNightlyNetworkHeal | 
|                          | TempComfort                   | Settings: '22.0'
|                          | TempHome                      | Settings: '20.0'

#### /json.htm?type=notifications
Not used yet. Nice to validate `subsystem` in the [Notification](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/notification.py) class.
```JSON
{
   "notifiers" : [
      {
         "description" : "browser",
         "name" : "browser"
      },
      {
         "description" : "clickatell",
         "name" : "clickatell"
      },
      {
         "description" : "email",
         "name" : "email"
      },
      {
         "description" : "gcm",
         "name" : "gcm"
      },
      {
         "description" : "http",
         "name" : "http"
      },
      {
         "description" : "kodi",
         "name" : "kodi"
      },
      {
         "description" : "lms",
         "name" : "lms"
      },
      {
         "description" : "nma",
         "name" : "nma"
      },
      {
         "description" : "prowl",
         "name" : "prowl"
      },
      {
         "description" : "pushalot",
         "name" : "pushalot"
      },
      {
         "description" : "pushbullet",
         "name" : "pushbullet"
      },
      {
         "description" : "pushover",
         "name" : "pushover"
      },
      {
         "description" : "pushsafer",
         "name" : "pushsafer"
      },
      {
         "description" : "telegram",
         "name" : "telegram"
      }
   ],
   "status" : "OK",
   "title" : "Notifications"
}
```
The notifiers `browser`, `clickatell` and `email` are not described. Reason?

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
