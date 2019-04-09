
## Récupérer l'URL d'un media

On connait l'id du media (`$media_id = $node->get('field_panoramic')->getValue()[0]['target_id'];`)

```php
/**
 * Get media URL from its id.
 * @param $media_id - Media id
 *
 * @return bool|string - false | Media URL
 */
function _get_media_url_from_id($media_id) {

  if (!$media_id)
    return false;

  $media = \Drupal::entityManager()->getStorage('media')->load($media_id);
  $fid = $media->field_image->target_id;

  if (!$fid)
    return false;

  $file = Drupal\file\Entity\File::load($fid);
  if (!empty($file)) {
    $file_uri = $file->getFileUri();
    $file_url = file_create_url($file_uri);
  }

  return $file_url;
}
```



```php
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

  $file = Drupal\file\Entity\File::load($media_id);
  if (!empty($file)) {
    $file_uri = $file->getFileUri();
    $file_url = file_create_url($file_uri);
  }

  return $file_url;
}
```