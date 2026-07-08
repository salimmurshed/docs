# Overview for `DefaultFirebaseOptions`

## Description

Default [FirebaseOptions] for use with your Firebase apps.

 Example:
 ```dart
 import 'firebase_options.dart';
 // ...
 await Firebase.initializeApp(
   options: DefaultFirebaseOptions.currentPlatform,
 );
 ```

## Members

- **web**: `FirebaseOptions`
- **android**: `FirebaseOptions`
- **ios**: `FirebaseOptions`
- **macos**: `FirebaseOptions`
