# Overview for `_FakeUrlLauncherApi`

## Description



## Dependencies

- UrlLauncherApi

## Members

- **argument**: `String?`
  The argument that was passed to an API call.

- **canLaunch**: `bool`
  Controls the behavior of the fake canLaunch implementations.

 - [canLaunchUrl] returns this value.
 - [launchUrl] returns this value if [throwError] is false.

- **throwError**: `bool`
  Whether to throw a platform exception.

