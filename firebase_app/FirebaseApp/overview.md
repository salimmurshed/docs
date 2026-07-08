# Overview for `FirebaseApp`

## Description

Represents a single Firebase app instance.

 You can get an instance by calling [Firebase.app()].

## Members

- **_delegate**: `FirebaseAppPlatform`
## Constructors

### _
A [FirebaseApp] instance can only be accessed from a call to `app()` on
 [FirebaseCore].

 This constructor ensures that the delegate instance it is
 constructed with is one which extends [FirebaseAppPlatform].

#### Parameters

- `_delegate`: `dynamic`
