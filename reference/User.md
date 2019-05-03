* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Constants

## Methods
| Method             | Description                              | Example
| :---               | :---                                     | :---
| **__init__**       | Initializes the User class               | server = dom.Server()<br/># Existing user<br/>user1 = dom.User(server, 2)<br/>user2 = dom.User(server, user="User2", password="test")
| **add**            | Adds an user                             | user.add()
| **add_tab**        | Adds access to a tab for the user        | user.add_tab(user.USER_TAB_SWITCHES)
| **delete**         | Deletes user                             | user.delete()
| **exists**         | Check whether user exists                | if user.exists():<br/>    …
| **has_tab**        | Easy way to check tabs                   | if user.has_tab(user.USER_TAB_SWITCHES):<br/>    …
| **remove_tab**     | Remove tab for user                      | user.remove_tab(user.USER_TAB_SWITCHES)


## Properties

| Property              | Set   | Description
| :---                  | :---: | :---

## Example

### Script

Script used here can be found at [test_user.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_user.py)

### Output

```pypylog
$ python3 test_user.py
********************************************************************************
Test script ........... : test_user.py
********************************************************************************
User(Server("localhost", "8080"), None: "user_not_existance")
User(Server("localhost", "8080"), None: "test")
User(Server("localhost", "8080"), 1: "test")
Password: 098f6bcd4621d373cade4e832627b4f6
Password: 05a671c66aefea124cc08b76ea6d30bb
Tabs: 0
Tabs: 65
Has tab USER_TAB_FLOORPLAN: True
Has tab USER_TAB_WEATHER: False
User(Server("localhost", "8080"), 1: "test renamed")
```

