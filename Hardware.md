[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Hardware

## Methods

Method     | Description                                  | Example
:---       | :---                                         | :---
\_\_init__ | Initializes the Hardwareclass                | hw = dom.Hardware(server, idx="180")<br/>hw = dom.Hardware(server, Type=15, Port=1, Name="Sensors1", Enabled="true")
add        | This adds hardware to the system             | hw.add()
exists     | Check whether the hardware exists            | if hw.exists(): ...
delete     | Deletes the hardware from Domoticz           | hw.delete()
update     | Update the hardware in Domoticz              | hw.update()

For Type look at [_eHardwareTypes](https://github.com/domoticz/domoticz/blob/development/main/RFXNames.h).