Create test_server.py

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import domoticz_api as dom


def main():
    server = dom.Server(address="192.168.0.13")
    print(server)


if __name__ == "__main__":
    main()
```

and run


```
$ python3 test_server.py
Server
  address: 192.168.0.13
  port: 8080
    AstrTwilightEnd: 23:22
    AstrTwilightStart: 03:56
    CivTwilightEnd: 21:35
    CivTwilightStart: 05:44
    DayLength: 14:35
    NautTwilightEnd: 22:23
    NautTwilightStart: 04:55
    SunAtSouth: 13:05
    Sunrise: 06:22
    Sunset: 20:57

```
