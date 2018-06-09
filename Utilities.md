[Home](https://github.com/Xorfor/Domoticz-API/wiki) / Utilities

The following functies can be used:

| Properties     | Description
| :---           | :---
| machine        | Returns the machine type, e.g. `i386`. An empty string is returned if the value cannot be determined.
| node           | Returns the computer's network name (may not be fully qualified!). An empty string is returned if the value cannot be determined.
| os_version     | Returns the system's release version, e.g. `#3 on degas`. An empty string is returned if the value cannot be determined.
| os_release     | Returns the system's release, e.g. `2.2.0` or `NT` An empty string is returned if the value cannot be determined.
| processor      | Returns the (real) processor name, e.g. `armv7l`.
| python_version | Returns the Python version as string `major.minor.patchlevel`.
| system         | Returns the system/OS name, e.g. `Linux`, `Windows`, or `Java`. An empty string is returned if the value cannot be determined.
| version        | Returns the API version as string `major.minor.micro`.
| version_major  | Returns the API major version.
| version_minor  | Returns the API minor version.
| version_micro  | Returns the API micro version.

| Function                     | Description
| :---                         | :---
| os_command(command, options) | Execute an OS command. E.g<br/>`res = dom.os_command("/opt/vc/bin/vcgencmd", "measure_temp")`<br/>Returns the output of the OS command.
| TempC2F(celsius)             | Converts the given temperature in degrees Celsius to degrees Fahrenheit.
| TempF2C(fahrenheit)          | Converts the given temperature in degrees Fahrenheit to degrees Celsius.

## Examples

### Script
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    print("DomoticzAPI version: " + dom.version())
    print("System: " + dom.system())
    print("Machine: " + dom.machine())
    print("Node: " + dom.node())
    print("Processor: " + dom.processor())
    print("OS Version: " + dom.os_version())
    print("OS Release: " + dom.os_release())
    print("Python version: " + dom.python_version())

    print("-273.15 C = " + str(dom.TempC2F(-273.15)) + " F")
    print("-40 C = " + str(dom.TempC2F(-40)) + " F")
    print("0 C = " + str(dom.TempC2F(0)) + " F")
    print("20 C = " + str(dom.TempC2F(20)) + " F")
    print("100 C = " + str(dom.TempC2F(100)) + " F")
    print("\n")
    print("-40 F = " + str(dom.TempF2C(-40)) + " C")
    print("0 F = " + str(dom.TempF2C(0)) + " C")
    print("68 F = " + str(dom.TempF2C(68)) + " C")
    print("100 F = " + str(dom.TempF2C(100)) + " C")
    res = dom.os_command("/opt/vc/bin/vcgencmd", "measure_temp")
    print("CPU temperature: " + res.split("=")[1][:-3])
    res = dom.os_command("ls", "-al")
    print("ls: " + str(res))


if __name__ == "__main__":
    main()
```

### Result

```
DomoticzAPI version: 0.2.0
System: Linux
Machine: armv7l
Node: Test
Processor:
OS Version: #1098 SMP Fri Mar 9 19:11:42 GMT 2018
OS Release: 4.9.80-v7+
Python version: 3.5.3
-273.15 C = -459.66999999999996 F
-40 C = -40.0 F
0 C = 32.0 F
20 C = 68.0 F
100 C = 212.0 F


-40 F = -40.0 C
0 F = -17.77777777777778 C
68 F = 20.0 C
100 F = 37.77777777777778 C
CPU temperature: 44.4
ls: total 56
drwxr-xr-x  4 pi pi 4096 Jun  9 22:49 .
drwxr-xr-x 18 pi pi 4096 Aug 29  2017 ..
drwxr-xr-x  3 pi pi 4096 Jun  9 23:19 DomoticzAPI
-rwxr--r--  1 pi pi 7413 Apr 30 22:17 plugin.py
drwxr-xr-x  2 pi pi 4096 May 23 21:07 __pycache__
-rwxr--r--  1 pi pi  229 May 18 20:21 sources.txt
-rwxr--r--  1 pi pi 1919 May 30 18:42 test_device.py
-rwxr--r--  1 pi pi  488 Jun  9 22:44 test_dom.py
-rwxr--r--  1 pi pi 1321 May 28 19:16 test_hardware.py
-rwxr--r--  1 pi pi  920 May 28 14:30 test_notification.py
-rwxr--r--  1 pi pi 1199 Jun  9 22:15 test_server.py
-rwxr--r--  1 pi pi 2516 May 16 22:06 test_uservariable.py
-rwxr--r--  1 pi pi 1183 Jun  9 22:49 test_utilities.py
```