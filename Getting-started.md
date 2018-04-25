Create a python file like
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import domoticz_api as dom
```
Now create a variable
```python
def main():
    server = dom.Server(address="192.168.0.13")
    var1 = dom.UserVariable(server, "Test1")
    var1.add()
    print(var1)

if __name__ == "__main__":
    main()
```

Run this script

```pypylog
$ python3 test.py
Server
  address: 192.168.0.13
  port: 8080

type: string value:
UserVariable:
  idx:
  name: Test1
  type: string (2)
  value:
  status:
  lastupdate:
```