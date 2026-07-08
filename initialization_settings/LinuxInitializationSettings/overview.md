# Overview for `LinuxInitializationSettings`

## Description

Plugin initialization settings for Linux.

## Members

- **defaultActionName**: `String`
  Name of the default action (usually triggered by clicking
 the notification).
 The name can be anything, though implementations are free not to
 display it.

- **defaultIcon**: `LinuxNotificationIcon?`
  Specifies the default icon for notifications.

- **defaultSound**: `LinuxNotificationSound?`
  Specifies the default sound for notifications.
 Typical value is `ThemeLinuxSound('message')`

- **defaultSuppressSound**: `bool`
  Causes the server to suppress playing any sounds, if it has that ability.
 This is usually set when the client itself is going to play its own sound.

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxInitializationSettings]

