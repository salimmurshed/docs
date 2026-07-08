# Overview for `LinuxPlatformInfoData`

## Description

Represents Linux platform-specific info

## Members

- **appName**: `String?`
  Application name

- **assetsPath**: `String?`
  Path to the Flutter Assets directory

- **runtimePath**: `String?`
  The base directory relative to which user-specific runtime files and
 other file objects should be placed
 (Corresponds to `$XDG_RUNTIME_DIR` environment variable).
 Please see XDG Base Directory Specification https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html
 If `$XDG_RUNTIME_DIR` is not set, the following directory structure is used: `/[$TMPDIR|tmp]/APP_NAME/USER_ID/SESSION_ID`

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxPlatformInfoData].

