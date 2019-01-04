* [Methods](#methods)
* [Functions](#functions)
* [Examples](#examples)

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the Setting class                | server = dom.Server()

## Functions

| Function | Description
| :---     | :---
| value    | Retrieves the value from the specified setting.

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