# Overview for `LinuxNotificationTimeout`

## Description

The timeout of the Linux notification.

## Members

- **value**: `int`
  The integer representation in milliseconds.

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxNotificationTimeout]
 with a given [value] in milliseconds.

### fromDuration
Constructs an instance of [LinuxNotificationTimeout]
 with a given [Duration] value.

#### Parameters

- `duration`: `Duration`
### systemDefault
Constructs an instance of [LinuxNotificationTimeout]
 with a [value] equal to `-1`.
 The system default timeout value will be used.

### expiresNever
Constructs an instance of [LinuxNotificationTimeout]
 with a [value] equal to `0`. The notification will be never expires.

