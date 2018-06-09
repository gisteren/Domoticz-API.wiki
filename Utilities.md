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
