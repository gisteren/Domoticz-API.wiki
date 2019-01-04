There is no standard Domoticz API/JSON interface to get the translations from Domoticz. This API is using the url `/i18n/domoticz-XX.json`, where XX is the 2-letter code for the language, like `en`, `fr`, `nl`, `de`, etc.

* [Methods](#methods)
* [Functions](#functions)
* [Examples](#examples)

## Methods

| Method         | Description                   | Example
| :---           | :---                          | :---
| **\_\_init__** | Initializes the Translation class | `server = dom.Server()` This will also initiate the Translation class in this Server.

## Functions

| Function  | Description
| :---      | :---
| **value** | Retrieves the translation from the specified string, eg. `server.translation.value("Hurricane")`. If the string is not found, the untranslated string will be returned.

## Properties
| Function     | Description
| :---         | :---
| **language** | The language use for the translations. If `None` is specified, the language will be use as specified in Domoticz

## Examples

### Script

Script used here can be found at [test_translation.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_translation.py)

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