[Home](https://github.com/Xorfor/Domoticz-API/wiki)/Notification
## Methods

| Method     | Description                                  | Example
| :---       | :---                                         | :---
| \_\_init__ | Initializes the Server class                 | notification = dom.Notification(server)
| send       | Sends the notification                       | notification.send()

## Properties

| Property          | Description
| :---              | :---
| body              | A string you want to use as message body
| server            | Domoticz server
| status            | Gives the the status of the latest notification result returned by Domoticz.
| subject           | A string you want to use as subject
| subsystem         | The notification method you want to use

### Subsytem
The following subsystem can be used:
```
gcm
http
kodi
lms
nma
prowl
pushalot
pushbullet
pushover
pushsafer
```
## Examples

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    server = dom.Server(address="192.168.0.13")
    notification = dom.Notification(server)
    notification.subject = "Test"
    notification.body = "Hello World!"
    print(notification)
    notification.send()
    print("Result = {}".format(notification.api_status))
    notification.subject = "Test only for Kodi"
    notification.subsystem = "kodi"
    print(notification)
    notification.send()
    print("Result = {}".format(notification.api_status))
    print("Title = {}".format(notification.api_title))

if __name__ == "__main__":
    main()
```

and run

```
$ python3 test_notification.py
Notification(Test)
Result = OK
Notification(Test only for Kodi)
Result = OK
Title = SendNotification
```