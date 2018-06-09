[Home](https://github.com/Xorfor/Domoticz-API/wiki) / Utilities

The following functies can be used:

| Properties     | Description
| :---           | :---
| machine        | Returns the machine type, e.g. ```i386```. An empty string is returned if the value cannot be determined.
| node           | Returns the computer's network name (may not be fully qualified!). An empty string is returned if the value cannot be determined.
| os_version     | Returns the system's release version, e.g. ```#3 on degas```. An empty string is returned if the value cannot be determined.
| os_release     | Returns the system's release, e.g. ```2.2.0``` or ```NT``` An empty string is returned if the value cannot be determined.
| processor      | Returns the (real) processor name, e.g. ```armv7l```.
| python_version | Returns the Python version as string ```major.minor.patchlevel```.
| system         | Returns the system/OS name, e.g. ```Linux```, ```Windows```, or ```Java```. An empty string is returned if the value cannot be determined.
| version        | Returns the API version as string ```major.minor.micro```.
| version_major  | Returns the API major version.
| version_minor  | Returns the API minor version.
| version_micro  | Returns the API micro version.

| Function                     | Description
| :---                         | :---
| os_command(command, options) | Execute an OS command. E.g. `res = dom.os_command("/opt/vc/bin/vcgencmd", "measure_temp")`. Returns the output of the OS command.
| TempC2F(celsius)             | Converts the given temperature in degrees Celsius to degrees Fahrenheit.
| TempF2C(fahrenheit)          | Converts the given temperature in degrees Fahrenheit to degrees Celsius.

## Examples

