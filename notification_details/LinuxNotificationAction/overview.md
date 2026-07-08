# Overview for `LinuxNotificationAction`

## Description

Represents an action, that send a request message back to the notification
 client when invoked. This functionality may not be implemented by the
 notification server, conforming clients should check if it's available using
 [LinuxServerCapabilities].
 For more information, please see Desktop Notifications Specification https://specifications.freedesktop.org/notification-spec/latest/ar01s02.html

## Members

- **key**: `String`
  Unique ID for this action. This ID will be sent back in the action handler
 defined in [FlutterLocalNotificationsPlugin].

 If [LinuxNotificationDetails.keyAsIconName] is `true`,
 the server will attempt to interpret [key] as a named icon.
 [label] will be used to annotate the icon for accessibility purposes.
 The icon name should be compliant with the Freedesktop.org Icon Naming Specification https://specifications.freedesktop.org/icon-naming-spec/latest/

- **label**: `String`
  Label to show to the user.

## Constructors

### Unnamed Constructor
Constructs a [LinuxNotificationAction] object.

