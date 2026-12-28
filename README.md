# uploader
LiftKit library for uploading files

## File extension allow list

Uploads are restricted to a safe default set of file extensions (images, documents, audio,
video and a few archive formats). Anything else is rejected with an `Upload` exception
whose code is `Uploader::ERROR_EXTENSION`. Matching is case-insensitive and uses the final
extension of the file name. A custom destination name passed to `execute()` is checked too.

```php
$uploader = new Uploader('fieldName');

// Add to the defaults
$uploader->allowExtension('json', 'xml');

// Replace the defaults entirely
$uploader->setAllowedExtensions(array('jpg', 'png'));

// Allow files with no extension
$uploader->allowExtension('');

// Turn the check off (allows any file type, including executable scripts)
$uploader->restrictExtensions(false);

$uploader->execute('/path/to/uploads');
```

`Uploader::getDefaultExtensions()` returns the default list.
