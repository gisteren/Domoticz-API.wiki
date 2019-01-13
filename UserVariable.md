* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| **\_\_init__** | Initializes the UserVariables class          | var = dom.UserVariable(server, "Test", dom.UserVariable.UVE_TYPE_FLOAT, "1.23")
| **add**        | Will add the user variable to Domoticz       | var.add()
| **delete**     | Delete the variable in Domoticz              | var.delete()
| **exists**     | Will check whether the variable already exists in Domoticz | if var.exists():<br/>&nbsp;&nbsp;&nbsp;&nbsp;...

## Properties

| Property       | Set   | Description
| :---           | :---: | :---
| **idx**        |       | Gives you the Idx value as can be found on the `User variables` page in Domoticz.
| **lastupdate** |       | Date and time of the last update in Domoticz.
| **name**       |  ✔️  | Get or set the name of the variable.
| **type**       |  ✔️  | Get or set the type of the variable. Look at [Variable types](#variable-types).
| **value**      |  ✔️  | Get or set the value of the variable.

### Variable types

| Type                  | Description
| :---                  | :---
| **UVE_TYPE_INTEGER**  | Integer, e.g. -1, 1, 0, 2, 10
| **UVE_TYPE_FLOAT**    | Float, e.g. -1.1, 1.2, 3.1
| **UVE_TYPE_STRING**   | String, e.g. "abc"
| **UVE_TYPE_DATE**     | Date in format DD/MM/YYYY
| **UVE_TYPE_TIME**     | Time in 24 hr format HH:MM
| **UVE_TYPE_DATETIME** | Datetime in format DD/MM/YYYY HH:MM

### Examples

#### Script

Script used here can be found at [test_uservariable.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_uservariable.py)

#### Output

```pypylog
$ python3 uservariable.py
********************************************************************************
Test script ........... : test_uservariable.py
********************************************************************************

--------------------------------------------------------------------------------
Add
--------------------------------------------------------------------------------
'API Test 1' NOT exists in Domoticz
Add uservariable 'API Test 1'
UserVariable(Server("localhost", "8080"), 1: "API Test 1", 1, "1.23")
'API Test 1' exists in Domoticz

--------------------------------------------------------------------------------
Add
--------------------------------------------------------------------------------
UserVariable(Server("localhost", "8080"), 2: "API Test 2", 0, "1")

--------------------------------------------------------------------------------
Change value
--------------------------------------------------------------------------------
UserVariable(Server("localhost", "8080"), 1: "API Test 1", 1, "11.87")
UserVariable(Server("localhost", "8080"), 2: "API Test 2", 0, "11")

--------------------------------------------------------------------------------
Update variable
--------------------------------------------------------------------------------
UserVariable(Server("localhost", "8080"), 2: "API Test 3", 0, "11")
UserVariable(Server("localhost", "8080"), 2: "API Test 3", 2, "11")
UserVariable(Server("localhost", "8080"), 2: "API Test 3", 2, "Hello world")

--------------------------------------------------------------------------------
Cleanup test data
--------------------------------------------------------------------------------
UserVariable(Server("localhost", "8080"), None: "API Test 1", 1, "11.87")
UserVariable(Server("localhost", "8080"), None: "API Test 3", 2, "Hello world")
```