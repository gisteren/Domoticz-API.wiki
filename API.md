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

### Example
