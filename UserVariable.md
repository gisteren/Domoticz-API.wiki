[Home](https://github.com/Xorfor/Domoticz-API/wiki) / UserVariable

## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the UserVariables class          | var = dom.UserVariable(server, "Test", "float", "1.23")
| add        | Will add the user variable to Domoticz       | var.add()
| delete     | Delete the variable in Domoticz              | var.delete()
| exists     | Will check whether the variable already exists in Domoticz | if var.exists():<br/>  ...
| update     | Update the value of the variable in Domoticz | var2 = dom.UserVariable(server, "Test2", "float")<br/>var2.add()<br/>var2.value = "11.87"<br/>var2.update()

## Properties

| Property        | Description
| :---            | :---
| api_status      | Gives the the status of the latest call returned by Domoticz.
| api_title       | Gives the title of the latest call returned by Domoticz.
| api_querystring | Querystring string used in the url from the last API call
| idx             | Gives you the Idx value as can be found on the `User variables` page in Domoticz.
| lastupdate      | Date and time of the last update in Domoticz.
| name            | Gets the name of the variable.
| type            | To get the type of the variable. Look at [Variable types](#variable-types).
| value           | To get or set the value of the variable.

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

# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
# For this test, first create a uservariable in Domoticz with the name Test0
# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

import DomoticzAPI as dom


def main():
    #server = dom.Server(address="192.168.0.13")
    #server = dom.Server(address="127.0.0.1")
    server = dom.Server()

    # Define an user variable only by name, which does exists in Domoticz
    var0 = dom.UserVariable(server, "Test0")
    print(var0)
    print("Check {}".format(var0.name))
    if var0.exists():
        print("{} exists in Domoticz".format(var0.name))
    else:
        print("{} NOT exists in Domoticz".format(var0.name))

    print("\n")
    # Define an user variable only by name, which does not exists in Domoticz
    var1 = dom.UserVariable(server, "Test1")
    print(var1)
    print("Check {}".format(var1.name))
    if var1.exists():
        print("{} exists in Domoticz".format(var1.name))
    else:
        print("{} NOT exists in Domoticz".format(var1.name))

    print("\n")
    # Create an new user variable
    var2 = dom.UserVariable(server, "Test2", "float", "1.23")
    print("Add {}".format(var2.name))
    var2.add()
    print(var2)
    if var2.exists():
        print("{} exists in Domoticz".format(var2.name))
    else:
        print("{} NOT exists in Domoticz".format(var2.name))
    var2.value = "11.87"
    print("Update {}".format(var2.name))
    var2.update()
    print(var2)
    print("Delete {}".format(var2.name))
    var2.delete()
    if var2.exists():
        print("{} exists in Domoticz".format(var2.name))
    else:
        print("{} NOT exists in Domoticz".format(var2.name))

    print("\n")
    var3 = dom.UserVariable(server, "Test3", "integer")
    print(var3)
    flt = 4.56
    print("Update value for {}({}) with: {}".format(var3.name, var3.type, flt))
    var3.value = flt
    print("Add {}".format(var3.name))
    var3.add()
    print(var3)
    if var3.exists():
        print("{} exists in Domoticz".format(var3.name))
    else:
        print("{} NOT exists in Domoticz".format(var3.name))
    print("Delete {}".format(var3.name))
    var3.delete()
    if var3.exists():
        print("{} exists in Domoticz".format(var3.name))
    else:
        print("{} NOT exists in Domoticz".format(var3.name))


if __name__ == "__main__":
    main()
```

Run this script

```pypylog
$ python3 test.py
UserVariable(Server("127.0.0.1", "8080"), "Test0", "integer", "0")
Check Test0
Test0 exists in Domoticz


UserVariable(Server("127.0.0.1", "8080"), "Test1", "string", "")
Check Test1
Test1 NOT exists in Domoticz


Add Test2
UserVariable(Server("127.0.0.1", "8080"), "Test2", "float", "1.23")
Test2 exists in Domoticz
Update Test2
UserVariable(Server("127.0.0.1", "8080"), "Test2", "float", "11.87")
Delete Test2
Test2 NOT exists in Domoticz


UserVariable(Server("127.0.0.1", "8080"), "Test3", "integer", "")
Update value for Test3(integer) with: 4.56
Add Test3
UserVariable(Server("127.0.0.1", "8080"), "Test3", "integer", "4")
Test3 exists in Domoticz
Delete Test3
Test3 NOT exists in Domoticz
```