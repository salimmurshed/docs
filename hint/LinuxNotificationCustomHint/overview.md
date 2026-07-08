# Overview for `LinuxNotificationCustomHint`

## Description

Represents a custom Linux notification hint.
 Hints are a way to provide extra data to a notification server that
 the server may be able to make use of.
 For more information, please see Desktop Notifications Specification https://specifications.freedesktop.org/notification-spec/latest/ar01s08.html

## Members

- **name**: `String`
  Name of this hint.
 The vendor hint name should be in the form of `x-vendor-name`.

- **value**: `LinuxHintValue<T>`
  Value corresponding to the hint.

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxNotificationCustomHint].

