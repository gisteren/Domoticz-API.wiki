* [Methods](#methods)
* [Properties](#properties)
* [Example](#example)

## Methods

| Method         | Description                                  | Example
| :---           | :---                                         | :---
| **\_\_init__** | Initializes the Plan class                   | plan = dom.Plan( ... )
| exists         | Check whether the Plan exists                | if plan.exists():<br/>&nbsp;&nbsp;&nbsp;&nbsp;…

## Properties

| Property     | Set  | Description
| :---         | :--- | :---
| **devices**  |      | Number of devices in the room plan.
| **idx**      |      | Unique identifier of this plan, found as planid in the [Device](./Device) class.
| **name**     |      | Name of the plan.
| **order**    |      | Order for sorting the plans.
| **server**   |      | The [Server](./Server) class for this plan.

## Example
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
import DomoticzAPI as dom
import os

def main():
    print("********************************************************************************")
    print("Test script ........... : {}".format(os.path.basename(__file__)))
    print("********************************************************************************")
    server = dom.Server()
    plan1 = dom.Plan(server, 3) # Or use an other number as can be found as planid in a device
    print(plan1)
    print("api ................... : {}".format(server.api))
    print("querystring ........... : {}".format(server.api.querystring))
    print("exists ................ : {}".format(plan1.exists()))
    print("Name .................. : {}".format(plan1.name))
    print("Order ................. : {}".format(plan1.order))
    print("Devices ............... : {}".format(plan1.devices))


if __name__ == "__main__":
    main()
```