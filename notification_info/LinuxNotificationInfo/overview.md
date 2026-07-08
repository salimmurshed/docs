# Overview for `LinuxNotificationInfo`

## Description

Represents a Linux notification information

## Members

- **id**: `int`
  Notification id

- **systemId**: `int`
  Notification id, which is returned by the system,
 see Desktop Notifications Specification https://specifications.freedesktop.org/notification-spec/latest/

- **payload**: `String?`
  Notification payload, that will be passed back to the app
 when a notification is tapped on.

- **actions**: `List<LinuxNotificationActionInfo>`
  List of actions info

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxPlatformInfoData].

### fromJson
Constructs an instance of [LinuxPlatformInfoData] from [json].

#### Parameters

- `json`: `Map<String, dynamic>`
