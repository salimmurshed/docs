# Overview for `FileDialogResult`

## Description

The result from an open or save dialog.

## Members

- **paths**: `List<String>`
  The selected paths.

 Empty if the dialog was canceled.

- **typeGroupIndex**: `int?`
  The type group index (into the list provided in [SelectionOptions]) of
 the group that was selected when the dialog was confirmed.

 Null if no type groups were provided, or the dialog was canceled.

## Constructors

### Unnamed Constructor


