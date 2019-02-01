* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Methods

| Method             | Description                                  | Example
| :---               | :---                                         | :---
| **\_\_init__**     | Initializes the Hardware class               | `hw1 = dom.Hardware(server, idx="180")`
| **\_\_str__**      | A string representation of the Hardware object in the format "Hardware( _server_, _idx_: _name_, _hardwaretype_)" | eg. `Hardware(Server("localhost", "8080"), 5: "Test Hardware", 15)` 
| **add**            | This adds hardware to the Domoticz server    | `hw.add()`
| **add_virtual**    | Adds Dummy device. Same as add with Type=15  | `hw.add_virtual()`
| **delete**         | Deletes the hardware from Domoticz           | `hw.delete()`
| **exists**         | Check whether the hardware exists            | `if hw.exists(): ...`
| **isDummy**        | Returns True is hardware is Dummy            | `if hw.isDummy(): ...`
| **isPythonPlugin** | Returns True if hardware is a Python plugin  | `if hw.isPythonPlugin(): ...`
 
## Properties

| Property        | Set   | Description
| :---            | :---: | :---
| **address**     |  ✔️  | Address
| **datatimeout** |  ✔️  | Value for datatimeout
| **enabled**     |  ✔️  | Enabled
| **extra**       |  ✔️  | Value for extra
| **idx**         |       | Unique id from the hardware
| **mode1**       |  ✔️  | Mode1
| **mode2**       |  ✔️  | Mode2
| **mode3**       |  ✔️  | Mode3
| **mode4**       |  ✔️  | Mode4
| **mode5**       |  ✔️  | Mode5
| **mode6**       |  ✔️  | Mode6
| **name**        |  ✔️  | Name of the hardware
| **password**    |  ✔️  | Password
| **port**        |  ✔️  | Port
| **serialport**  |  ✔️  | Serialport
| **server**      |  ✔️  | The [Server](./Server) class for this hardware
| **type** (*)    |  ✔️  | Hardwaretype
| **type_name**   |      | The description as listed in the Domoticz GUI.
| **username**    |  ✔️  | Username 

(*) For `type` look at [_eHardwareTypes](https://github.com/domoticz/domoticz/blob/development/main/RFXNames.h).

## Examples

### Script

Script used here can be found at [test_hardware.py](https://github.com/Xorfor/Domoticz-API/blob/master/DomoticzAPI/tests/test_hardware.py)

### Output
```pypylog
$  python3 test_hardware.py
********************************************************************************
Test script...................: test_hardware.py
********************************************************************************

--------------------------------------------------------------------------------
Create hw2 Class
--------------------------------------------------------------------------------
hw2...........................: Hardware(Server("localhost", "8080"), None: "Test API hw2", 15)

--------------------------------------------------------------------------------
Add hw2 to Domoticz
--------------------------------------------------------------------------------
hw2...........................: Hardware(Server("localhost", "8080"), 25: "Test API hw2", 15)
type_name.....................: Dummy (Does nothing, use for virtual switches only)

--------------------------------------------------------------------------------
Create class hw1 from hw2 in Domoticz
--------------------------------------------------------------------------------
hw1...........................: Hardware(Server("localhost", "8080"), 25: "Test API hw2", 15)

--------------------------------------------------------------------------------
Rename hw2
--------------------------------------------------------------------------------
hw2...........................: Hardware(Server("localhost", "8080"), 25: "Test API hw2 renamed", 15)

--------------------------------------------------------------------------------
Delete hw2 to Domoticz
--------------------------------------------------------------------------------
hw2...........................: Hardware(Server("localhost", "8080"), None: "Test API hw2 renamed", 15)

--------------------------------------------------------------------------------
Modify object hw2 and add to Domoticz
--------------------------------------------------------------------------------
hw2...........................: Hardware(Server("localhost", "8080"), None: "Test API hw2 renamed", 15)
hw2...........................: Hardware(Server("localhost", "8080"), 25: "Test API hw2 renamed", 15)

--------------------------------------------------------------------------------
Clean up test data
--------------------------------------------------------------------------------
hw1...........................: Hardware(Server("localhost", "8080"), None: "Test API hw2", 15)
hw2...........................: Hardware(Server("localhost", "8080"), None: "Test API hw2 renamed", 15)
```