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
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    server = dom.Server()
    plan1 = dom.Plan(server, 2)
    print(plan1)
    print("Name: " + plan1.name)
    print("Order: " + str(plan1.order))
    print("Devices: " + str(plan1.devices))


if __name__ == "__main__":
    main()
```