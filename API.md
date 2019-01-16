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
| **querystring** |  ✔️  | Gives the latest querystring used by this API call to access Domoticz. Eg: `type=deletedevice&idx=29`
| **payload**     |       | The `result` part of the Domoticz response
| **status**      |  ✔️  | Gives the `status` of the latest call returned by Domoticz. `OK` or `ERR`.
| **title**       |  ✔️  | Gives the `title` of the latest call returned by Domoticz. Eg: `getSunRiseSet`
| **url**         |       | The full url of the Domoticz API/JSON call. Eg: `http://localhost:8080/json.htm?type=command&param=getSunRiseSet`

### Examples

#### Script

Script used here can be found at [test_api.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_api.py)

#### Output

```pypylog
$ python3 test_setting.py
********************************************************************************
Test script ........... : test_api.py
********************************************************************************
Servertime ............... : 2019-01-16 23:11:12
ServertimeDT ............. : 2019-01-16 23:11:12
Sunrise .................. : 08:43
Sunset ................... : 16:59
SunsetDT ................. : 2019-01-16 16:59:00

server.api ............... : API(http://localhost:8080/json.htm?type=command&param=getSunRiseSet): getSunRiseSet-OK
server.api.data .......... : {'CivTwilightEnd': '17:38', 'CivTwilightStart': '08:04', 'NautTwilightStart': '07:21', 'NautTwilightEnd': '18:21', 'SunAtSouth': '12:05', 'AstrTwilightStart': '06:41', 'DayLength': '08:15', 'title': 'getSunRiseSet', 'Sunrise': '08:43', 'status': 'OK', 'Sunset': '16:59', 'ServerTime': '2019-01-16 23:11:12', 'AstrTwilightEnd': '19:01'}
server.api.message ....... : None
server.api.payload ....... : None
server.api.querystring ... : type=command&param=getSunRiseSet
server.api.status ........ : OK
server.api.title ......... : getSunRiseSet
server.api.url ........... : http://localhost:8080/json.htm?type=command&param=getSunRiseSet
```
