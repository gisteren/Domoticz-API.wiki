* [Constants](#constants)
* [Methods](#methods)
* [Properties](#properties)
* [Examples](#examples)

## Constants

| Name                       | Value
| :---                       | :---
| NSS_ALL                    |
| NSS_GOOGLE_CLOUD_MESSAGING | "gcm"
| NSS_HTTP                   | "http"
| NSS_KODI                   | "kodi"
| NSS_LOGITECH_MEDIASERVER   | "lms"
| NSS_NMA                    | "nma"
| NSS_PROWL                  | "prowl"
| NSS_PUSHALOT               | "pushalot"
| NSS_PUSHBULLET             | "pushbullet"
| NSS_PUSHOVER               | "pushover"
| NSS_PUSHSAFER              | "pushsafer"
| NSS_TELEGRAM               | "telegram"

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
The following subsystems can be used:

| Subsystem  | Description
| :---       | :---
|            | If not specified, notification will be send to all subsystems (default).
| gcm        | Google Cloud Messaging
| http       | Custom HTTP/Action
| kodi       | Kodi Media Player
| lms        | Logitech Media Server
| nma        | NMA (Android)
| prowl      | Prowl (iPhone/iPad)
| pushalot   | Pushalot (Windows/Windows Phone)
| pushbullet | Pushbullet
| pushover   | Pushover (Android/iOs)
| pushsafer  | Pushsafer (iOS/Android/Windows10) + ImageURL
| telegram   | Telegram

Check on Setup -> Settings: Notifications, for the correct setup for the notifications.

## Examples

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
import DomoticzAPI as dom


def main():
    server = dom.Server()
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