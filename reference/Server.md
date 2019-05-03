This class is used to define the Domoticz server.

* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Constants

### Defaults

| Constant             | Value
| :---                 | :---
| **DEFAULT_ADDRESS**  | "localhost"
| **DEFAULT_LANGUAGE** | "en"
| **DEFAULT_PORT**     | "8080"

## Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| **\_\_init__** | Initializes the Server class                 | `server = dom.Server()`
| **\_\_str__**  | A string representation of the class in the format 'Server(_address_, _port_)' | eg. `'Server("localhost", "8080")'`
| **exists**     | Check if server exist (address and port are correct ) | `if server.exists(): ...`
| **logmessage** | This adds a log message to the system        | `server.logmessage("Test")`
| **reboot**     | Reboot system                                | `server.reboot()`
| **shutdown**   | Shutdown system                              | `server.shutdown()`
| **update**     | Update Domoticz software on Server           | `server.update()`

## Properties

| Property                  | Set   | Description
| :---                      | :---: | :---
| **act_time**              |       | Current date time on the Domoticz server expressed as condensed UTC-label
| **address**               |  ✔️  | IP-address or hostname of your Domoticz installation.<br/>Default = `DEFAULT_ADDRESS`
| **api**                   |       | [API](./API) class
| **astrtwilightend**&nbsp;(*)   |       | Astronomical twilight start time. Format %H:%M
| **astrtwilightstart**&nbsp;(*) |       | Astronomical twilight end time. Format %H:%M
| **build_time**&nbsp;(*)        |       | Date time of the current Domoticz software
| **daylength**             |       | Day length in hh:mm:ss
| **civtwilightend**&nbsp;(*)    |       | Civil twilight end time. Format %H:%M
| **civtwilightstart**&nbsp;(*)  |       | Civil twilight start time. Format %H:%M
| **domoticzupdateurl**     |       | Url used to update Domoticz
| **dzvents_version**       |       | Current dzVents version
| **hash**                  |       | Github hash of the current Domoticz version
| **haveupdate**            |       | Domoticz update available?
| **is_day**                |       | True if day else False
| **is_night**              |       | True if night else False
| **language**              |       | Language. Default = `DEFAULT_LANGUAGE`
| **nauttwilightend**&nbsp;(*)   |       | Nautical twilight end time. Format %H:%M
| **nauttwilightstart**&nbsp;(*) |       | Nautical twilight start time. Format %H:%M
| **password**              |  ✔️  | Domoticz password
| **port**                  |  ✔️  | The port number of your Domoticz installation, this is optional.<br/>Default = `DEFAULT_PORT`
| **python_version**        |       | Description of the current Python version used by Domoticz
| **revision**              |       | Domoticz revision (?)
| **server**&nbsp;(*)            |       | Current date time on the Domoticz server. Format %Y-%m-%d %H:%M:%S
| **setting**               |       | [Setting](./Setting) class
| **sunatsouth**&nbsp;(*)        |       | Sun at south. Format %H:%M
| **sunrise**&nbsp;(*)           |       | Sunrise time. Format %H:%M
| **sunset**&nbsp;(*)            |       | Sunset time. Format %H:%M
| **systemname**            |       | System name
| **translation**           |       | [Translation](./Translation) class
| **user**                  |  ✔️  | Domoticz user
| **version**               |       | Current Domoticz version

(*) These properties have also a `*_dt` (eg. `sunrise_dt`) equivalent, which returns a [datetime](https://docs.python.org/3/library/datetime.html) object instead of a string.

## Examples

### Script

Script used here can be found at [test_server.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_server.py)

### Output

```pypylog
$ python3 test_server.py
********************************************************************************
Test script ................ : test_server.py (0.12.3-beta)
********************************************************************************

server ..................... : Server("localhost", "8080"): True

Domoticz version ........... : 4.10532
Build time ................. : 2019-02-28 15:51:54
DomoticzUpdateURL .......... : https://www.domoticz.com/download.php?channel=beta&type=release&system=linux&machine=armv7l
Update available ........... : False

--------------------------------------------------------------------------------
SunRiseSet
--------------------------------------------------------------------------------
servertime ................. : 2019-02-28 23:58:29
servertime_dt .............. : 2019-02-28 23:58:29
act_time ................... : 1551394709

Location set:
sunrise .................... : 07:30
sunset ..................... : 18:18
sunrise_dt ................. : 2019-02-28 07:30:00
sunset_dt .................. : 2019-02-28 18:18:00

--------------------------------------------------------------------------------
Log message
--------------------------------------------------------------------------------
querystring ................ : type=command&param=addlogmessage&message=DomoticzAPI.server.logmessage: Test 1
url ........................ : http://localhost:8080/json.htm?type=command&param=addlogmessage&message=DomoticzAPI.server.logmessage%3A%20Test%201

--------------------------------------------------------------------------------
Settings
--------------------------------------------------------------------------------
AcceptNewHardware .......... : 1
Latitude ................... : 52.411920
SecPassword ................ : d41d8cd98f00b204e9800998ecf8427e
```
### Domoticz log
In the Domoticz log you will see an entry of the Log message test:

```pypylog
...
2019-02-28 23:53:19.944 Status: Incoming connection from: ::1 
2019-02-28 23:53:23.433 Status: DomoticzAPI.server.logmessage: Test 1
... 
```

## Undocumented JSON URLs
* /json.htm?type=command&param=checkforupdate&forced=true
* /json.htm?type=command&param=downloadupdate
  * {
    "status" : "OK",
    "title" : "DownloadUpdate"
    }
* /json.htm?type=command&param=downloadready
  *  {
     "downloadok" : true,
     "status" : "OK",
     "title" : "DownloadReady"
     }
* /json.htm?type=command&param=execute_script&scriptname=update_domoticz&direct=true
