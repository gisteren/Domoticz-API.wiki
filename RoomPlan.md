* [Methods](#methods)
* [Properties](#properties)
* [Example](#example)

## Methods

| Method         | Description                                   | Example
| :---           | :---                                          | :---
| **\_\_init__** | Initializes the RoomPlan class                | roomplan = dom.RoomPlan( ... )
| **add**        | Add the named room plan                       | roomplan.add()
| **add_device** | Add device to the room plan                   | dev = dom.Device(server, 61)<br/>roomplan.add_device(dev)
| **delete**     | Delete this room plan                         | roomplan.delete()
| **delete_all_devices** | Delete all devices from the room plan | roomplan.delete_all_devices()
| **delete_device** | Delete specified device from the room plan | roomplan.delete_device(dev)
| **exists**     | Check whether the RoomPlan exists             | if roomplan.exists():<br/>&nbsp;&nbsp;&nbsp;&nbsp;…

### Warning
Unfortunately the json url `/json.htm?type=command&param=addplan&name=NAME` does not return the idx from the new created room plan. The API tries to find the idx. If 2 room plans exists with the same name (possible in Domoticz!), the first found idx will be returned.

## Properties

| Property     | Set   | Description
| :---         | :---: | :---
| **devices**  |       | Number of devices in the room plan
| **idx**      |       | Unique identifier of this room plan, found as planid in the [Device](./Device) class
| **name**     |  ✔️  | Name of the room plan (**not** unique in Domoticz!)
| **order**    |       | Order for sorting the room plans
| **server**   |       | The [Server](./Server) class for this room plan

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

## Undocumented JSON URLs
* /json.htm?type=command&param=getunusedplandevices&unique=true (false)
* /json.htm?type=command&param=addplanactivedevice&idx=IDX&activetype=XXX&activeidx=DEVICEIDX
* /json.htm?type=command&param=getplandevices&idx=IDX
* /json.htm?type=command&param=setplandevicecoords&idx=IDX&planidx=PLANIDX&xoffset=XOFFSET&yoffset=YOFFSET&DevSceneType=DEVSCENETYPE
* /json.htm?type=command&param=deleteallplandevices&idx=IDX
* /json.htm?type=command&param=changeplanorder&idx=IDX&way=0 (0=up, 1=down)
* /json.htm?type=command&param=changeplandeviceorder&idx=IDX&planid=PLANID&way=0 (0=up, 1=down)