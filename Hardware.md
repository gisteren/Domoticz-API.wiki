[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Hardware

## Methods

Method     | Description                                  | Example
:---       | :---                                         | :---
\_\_init__ | Initializes the Hardwareclass                | hw = dom.Hardware(server, idx="180")<br/>hw = dom.Hardware(server, Type=15, Port=1, Name="Sensors1", Enabled="true")
add        | This adds a log message to the system        | server.logmessage("Test")
delete     | Reboot system                                | server.reboot()
update     | Shutdown system                              | server.shutdown()

For Type look at [_eHardwareTypes](https://github.com/domoticz/domoticz/blob/development/main/RFXNames.h).