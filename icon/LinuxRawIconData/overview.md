# Overview for `LinuxRawIconData`

## Description

Represents an icon in the raw image data.

## Members

- **data**: `Uint8List`
  Raw data (decoded from the image format) for the image in bytes.

- **width**: `int`
  Width of the image in pixels

- **height**: `int`
  Height of the image in pixels

- **rowStride**: `int`
  The number of bytes per row in [data]

- **bitsPerSample**: `int`
  The number of bits in each color sample

- **channels**: `int`
  The number of channels in the image (e.g. 3 for RGB, 4 for RGBA).
 If [hasAlpha] is `true`, must be 4.

- **hasAlpha**: `bool`
  Determines if the image has an alpha channel

## Constructors

### Unnamed Constructor
Constructs an instance of [LinuxRawIconData].

