There is no standard Domoticz API/JSON interface to get the translations from Domoticz. This API is using the url `/i18n/domoticz-XX.json`, where XX is the 2-letter code for the language, like `en`, `fr`, `nl`, `de`, etc.

* [Methods](#methods)
* [Functions](#functions)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method         | Description                   | Example
| :---           | :---                          | :---
| **\_\_init__** | Initializes the Translation class | `server = dom.Server()` This will also initiate the Translation class in this Server.
| **\_\_str__**  | | `Translation(Server("localhost", "8080"): "en")`

## Functions

| Function  | Description
| :---      | :---
| **value** | Retrieves the translation from the specified string, eg. `server.translation.value("Hurricane")`. If the string is not found, the untranslated string will be returned.

## Properties
| Property     | Set  | Description
| :---         | :--- | :---
| **language** | ✔️ |The language used for the translations. If `None` is specified, the language will be use as specified in Domoticz

## Examples

### Script

Script used here can be found at [test_translation.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_translation.py)

### Output

```pypylog
$ python3 test_translation.py
********************************************************************************
Test script ........... : test_translation.py
********************************************************************************
Server language: en
Translation language: en
Translation language: nl
Hours (nl): Uren
Friday (nl): Vrijdag
Unkown string (nl): Unkown string
Hurricane (nl): Orkaan
Hurricane (fr): Ouragan
Hurricane (de): Orkan
Hurricane (en): Hurricane
```