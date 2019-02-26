This class is used to call the Domoticz API/JSON URL's. API is available in:

* [Server](./Server)

## Class

* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Example](#example)

### Constants

| Constant | Value
| :---     | :---
| **ERR**  | "ERR"
| **OK**   | "OK"

### Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| **\_\_init__** | Initializes the API class                    | api = dom.API(server)
| **call**       | This method will call Domoticz               | api.call("type=deletedevice&idx=29")

### Properties
The following properties are available in the API class.

| Property        | Set   | Description
| :---            | :---: | :---
| **data**        |       | The complete response from Domoticz
| **message**     |  ✔️  | Gives the message, sometimes returned by Domoticz.
| **payload**     |       | The `result` part of the Domoticz response
| **querystring** |  ✔️  | Gives the latest querystring used by this API call to access Domoticz. Eg: `type=deletedevice&idx=29`
| **status**      |  ✔️  | Gives the `status` of the latest call returned by Domoticz. `OK` or `ERR`.
| **title**       |  ✔️  | Gives the `title` of the latest call returned by Domoticz. Eg: `getSunRiseSet`
| **url**         |       | The full url of the Domoticz API/JSON call. Eg: `http://localhost:8080/json.htm?type=command&param=getSunRiseSet`

### Examples

#### Script

Script used here can be found at [test_api.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_api.py)

#### Output

```pypylog
$ python3 test_api.py
********************************************************************************
Test script ........... : test_api.py (0.12.2-beta)
********************************************************************************

--------------------------------------------------------------------------------
Current values
--------------------------------------------------------------------------------
server.servertime ........ : 2019-02-26 23:03:30
server.servertime_dt ..... : 2019-02-26 23:03:30
server.sunrise ........... : 07:35
server.sunset ............ : 18:14
server.sunset_dt ......... : 2019-02-26 18:14:00

--------------------------------------------------------------------------------
Current properties
--------------------------------------------------------------------------------
server.api ............... : API(http://localhost:8080/json.htm?type=command&param=getSunRiseSet): getSunRiseSet-OK
server.api.data .......... : {'SunAtSouth': '12:05', 'AstrTwilightStart': '05:41', 'status': 'OK', 'Sunrise': '07:35', 'title': 'getSunRiseSet', 'DayLength': '10:40', 'Sunset': '18:14', 'CivTwilightEnd': '18:48', 'NautTwilightEnd': '19:28', 'AstrTwilightEnd': '20:07', 'CivTwilightStart': '07:00', 'NautTwilightStart': '06:21', 'ServerTime': '2019-02-26 23:03:30'}
server.api.message ....... : None
server.api.payload ....... : None
server.api.querystring ... : type=command&param=getSunRiseSet
server.api.status ........ : OK
server.api.title ......... : getSunRiseSet
server.api.url ........... : http://localhost:8080/json.htm?type=command&param=getSunRiseSet

--------------------------------------------------------------------------------
Setting properties
--------------------------------------------------------------------------------
server.api.message         = test
server.api.message ....... : test
server.api.status          = test
server.api.status ........ : ERR
server.api.title           = test
server.api.title ......... : test
server.api.querystring     = type=command&param=getversion
server.api.querystring ... : type=command&param=getversion

--------------------------------------------------------------------------------
Call methods
--------------------------------------------------------------------------------
Method ................... : call with type=command&param=getversion

--------------------------------------------------------------------------------
New properties
--------------------------------------------------------------------------------
server.api ............... : API(http://localhost:8080/json.htm?type=command&param=getversion): GetVersion-OK
server.api.data .......... : {'dzvents_version': '2.4.14', 'status': 'OK', 'title': 'GetVersion', 'python_version': '3.5.3 (default, Sep 27 2018, 17:25:39) \n[GCC 6.3.0 20170516]', 'SystemName': 'linux', 'DomoticzUpdateURL': 'https://www.domoticz.com/download.php?channel=beta&type=release&system=linux&machine=armv7l', 'Revision': 10525, 'hash': '31571d5e', 'build_time': '2019-02-25 09:17:32', 'UseUpdate': True, 'HaveUpdate': False, 'version': '4.10525'}
server.api.message ....... : None
server.api.payload ....... : None
server.api.querystring ... : type=command&param=getversion
server.api.status ........ : OK
server.api.title ......... : GetVersion
server.api.url ........... : http://localhost:8080/json.htm?type=command&param=getversion
version .................. : 4.10525
```
