The some of the following url's are also used in this API, but not documented by Domoticz:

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
