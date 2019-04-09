
## Récupérer l'URL d'un media

On connait l'id du media (`$media_id = $node->get('field_panoramic')->getValue()[0]['target_id'];`)

```php

use Drupal\media\Entity\Media;
use Drupal\file\Entity\File;

/**
 * Get media URL from its id.
 * @param $media_id - Media id
 *
 * @return bool|string - false | Media URL
 */
function _get_media_url_from_id($media_id) {

  if (!$media_id) {
    return false;
  }

  $media = Media::load($media_id);
  $media_field = $media->get('field_media_image')->first()->getValue();

  $file = File::load($media_field['target_id']);
  if (!empty($file)) {
    $file_uri = $file->getFileUri();
    $file_url = file_create_url($file_uri);
  }

  return $file_url;
}
```

```php
$media_url = _get_media_url_from_id($media_id);
```