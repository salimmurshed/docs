# Overview for `LinuxNotificationDetails`

## Description

Configures notification details specific to Linux.
 The system may not support all features.

## Members

- **icon**: `LinuxNotificationIcon?`
  Specifies the notification icon.

- **sound**: `LinuxNotificationSound?`
  Specifies the notification sound.
 Typical value is `ThemeLinuxSound('message')`

- **category**: `LinuxNotificationCategory?`
  Specifies the category for notification.
 This can be used by the notification server to filter or
 display the data in a certain way.

- **urgency**: `LinuxNotificationUrgency?`
  Sets the urgency level for notification.

- **timeout**: `LinuxNotificationTimeout`
  Sets the timeout for notification.
 To set the default time, pass [LinuxNotificationTimeout.systemDefault]
 value. To set the notification to never expire,
 pass [LinuxNotificationTimeout.expiresNever].

 Note that the timeout may be ignored by the server.

- **resident**: `bool`
  When set the server will not automatically remove the notification
 when an action has been invoked. The notification will remain resident in
 the server until it is explicitly removed by the user or by the sender.
 This option is likely only useful when the server has
 the [LinuxServerCapabilities.persistence] capability.

- **suppressSound**: `bool`
  Causes the server to suppress playing any sounds, if it has that ability.
 This is usually set when the client itself is going to play its own sound.

- **transient**: `bool`
  When set the server will treat the notification as transient and
 by-pass the server's [LinuxServerCapabilities.persistence] capability,
 if it should exist.

- **location**: `LinuxNotificationLocation?`
  Specifies the location on the screen that the notification
 should point to.

- **defaultActionName**: `String?`
  Name of the default action (usually triggered by clicking
 the notification).
 The name can be anything, though implementations are free not to
 display it.

- **customHints**: `List<LinuxNotificationCustomHint>?`
  Custom hints list to provide extra data to a notification server that
 the server may be able to make use of. Before using, make sure that
 the server supports this capability, please see [LinuxServerCapabilities].

- **actions**: `List<LinuxNotificationAction>`
  Specify a list of actions associated with this notifications.

- **actionKeyAsIconName**: `bool`
  If `true`, the server will attempt to interpret
 [LinuxNotificationAction.key] as a named icon.
 [LinuxNotificationAction.label] will be used to annotate the icon for
 accessibility purposes. The icon name should be compliant with the
 Freedesktop.org Icon Naming Specification https://specifications.freedesktop.org/icon-naming-spec/latest/

 Note: before using, make sure that the server supports this capability,
 please see [LinuxServerCapabilities].

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxNotificationDetails].

