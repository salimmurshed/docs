# Method: `getSystemIdMap`

## Description

Returns a [Map] with the specified notification id as the key
 and the id, assigned by the system, as the value.

 Note: the system ID is unique only within the current user session,
 so it's undesirable to save it to persistable storage without any
 invalidation/update. For more information, please see
 Desktop Notifications Specification https://specifications.freedesktop.org/notification-spec/latest/ar01s02.html

## Return Type
`Future<Map<int, int>>`

