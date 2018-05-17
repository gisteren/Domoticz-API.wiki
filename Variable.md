[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Variable

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the UserVariables class          | var = dom.UserVariable(server, "Test", "float", "1.23")
| add        | Will add the user variable to Domoticz       | var.add()
| delete     | Delete the variable in Domoticz              | var.delete()
| exists     | Will check whether the variable already exists in Domoticz | if var.exists():<br/>  ...
| update     | Update the value of the variable in Domoticz | var2 = dom.UserVariable(server, "Test2", "float")<br/>var2.add()<br/>var2.value = "11.87"<br/>var2.update()

## Properties

| Property   | Description
| :---       | :---
| api_status | Gives the the status of the latest call returned by Domoticz.
| api_title  | 
| idx        | Gives you the Idx value as can be found on the `User variables` page in Domoticz.
| lastupdate | Date and time of the last update in Domoticz.
| name       | Gets the name of the variable.
| type       | To get the type of the variable. Look at [Variable types](#variable-types).
| value      | To get or set the value of the variable.

##### Variable types

| Type       | Description
| :---       | :---
| "integer"  | Integer, e.g. -1, 1, 0, 2, 10
| "float"    | Float, e.g. -1.1, 1.2, 3.1
| "string"   | String, e.g. "abc"
| "date"     | Date in format DD/MM/YYYY
| "time"     | Time in 24 hr format HH:MM
| "datetime" | Datetime in format DD/MM/YYYY HH:MM

## Examples

Create `test.py` like
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom
```
Now create a variable
```python
def main():
    server = dom.Server(address="192.168.0.13")
    var = dom.UserVariable(server, "Test", "float", "1.23")
    var.add()
    print(var)

if __name__ == "__main__":
    main()
```

Run this script

```pypylog
$ python3 test.py
UserVariable:
  idx: 2
  name: Test
  type: float (1)
  value: 1.23
  status: OK
  lastupdate: 2018-04-25 21:34:18
```

Check in Domoticz and you will find the created variable.