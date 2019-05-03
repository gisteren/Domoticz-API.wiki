* [Constants](#constants)
* [Methods](#methods)
* [Functions](#functions)
* [Example](#example)

## Constants
For a list of constants look at [settings.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/settings.py)

## Methods

| Method           | Description                   | Example
| :---             | :---                          | :---
| **\_\_init__**   | Initializes the Setting class | `server = dom.Server()` This will also initiate the Setting class in this Server.

## Functions

| Function         | Description
| :---             | :---
| **get_value**    | Retrieves the value from the specified setting, eg. `server.setting.get_value("BatterLowLevel"` or `server.setting.get_value(dom.Settings.KEY_ALLOWWIDGETORDERING)`
| **set_value**    | Set the value from the specified setting, eg. `server.setting.set_value("BatterLowLevel", 25)` or `server.setting.set_value(dom.Settings.KEY_ALLOWWIDGETORDERING, dom.Settings.SETTING_OFF)`

## Examples

### Script

Script used here can be found at [test_setting.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_setting.py)

### Output

```pypylog
$ python3 test_setting.py
********************************************************************************
Test script ........... : test_setting.py
********************************************************************************
Setting("Server("localhost", "8080")")
Title: Domoticz
BatterLowLevel: 10
AcceptNewHardware: 1
WeightUnit: 0
```