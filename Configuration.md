# General Configuration

## Thumbnail Folder
`setThumbnailFolder(String thumbnailPath)` or  
`setThumbnailFolder(File thumbnailPath)`
**Default Value:** NONE! This needs to be set before using, otherwise it will throw an exception.

Can be absolute or relative to current working directory.

## Thumbnail Size
`Thumbnailer.setImageSize(int imageWidth, int imageHeight, int otherOptions)`
**Default Values:** 160x120

The Width and Height of the resulting thumbnail. (`otherOptions` is currently not used; Thumbnails will always "fit one dimension" (cropping the other dimension) and "never scale up" (centering it on a white background instead).)

## Thumbnailers to use
`ThumbnailManager.registerThumbnailer(Thumbnailer thumbnailer)`
Add Classes that handle a specific document type to a ThumbnailManager which groups them together.

# Configuration of some specific Thumbnailers

## JODConverter

