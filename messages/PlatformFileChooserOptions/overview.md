# Overview for `PlatformFileChooserOptions`

## Description

Options for GKT file chooser.

 These correspond to gtk_file_chooser_set_* options.

## Members

- **allowedFileTypes**: `List<PlatformTypeGroup>?`
- **currentFolderPath**: `String?`
- **currentName**: `String?`
- **acceptButtonLabel**: `String?`
- **selectMultiple**: `bool?`
  Whether to allow multiple file selection.

 Nullable because it does not apply to the "save" action.

- **createFolders**: `bool?`
  Whether to allow new folder creation.

 Nullable because it does not apply to the "open" action.

## Constructors

### Unnamed Constructor


