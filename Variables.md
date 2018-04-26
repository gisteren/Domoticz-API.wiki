## Methods

## Properties

Property | Description
--- | ---
idx | Gives you the Idx value as can be found on the devices page in Domoticz


## Examples

Create `test.py` like
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import domoticz_api as dom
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