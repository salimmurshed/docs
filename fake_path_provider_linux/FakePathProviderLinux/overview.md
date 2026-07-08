# Overview for `FakePathProviderLinux`

## Description

Fake implementation of PathProviderLinux that returns hard-coded paths,
 allowing tests to run on any platform.

 Note that this should only be used with an in-memory filesystem, as the
 path it returns is a root path that does not actually exist on Linux.

## Dependencies

- PathProviderPlatform, PathProviderLinux

