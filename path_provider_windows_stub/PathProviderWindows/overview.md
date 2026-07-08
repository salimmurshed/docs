# Overview for `PathProviderWindows`

## Description

A stub implementation to satisfy compilation of multi-platform packages that
 depend on path_provider_windows. This should never actually be created.

 Notably, because path_provider needs to manually register
 path_provider_windows, anything with a transitive dependency on
 path_provider will also depend on path_provider_windows, not just at the
 pubspec level but the code level.

## Dependencies

- PathProviderPlatform

## Members

- **versionInfoQuerier**: `VersionInfoQuerier`
  Stub; see comment on VersionInfoQuerier.

## Constructors

### Unnamed Constructor
Errors on attempted instantiation of the stub. It exists only to satisfy
 compile-time dependencies, and should never actually be created.

