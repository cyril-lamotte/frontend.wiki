## Add link to image

```php

/**
 * Implements hook_preprocess_hook().
 */
function theme_preprocess_field(&$variables) {

  $field_name = $variables['field_name'];

  // Add wider image link to images.
  if (in_array($field_name, ['field_media_photos'])) {
    _link_to_modal_image($variables);
  }

}


/**
 * Implements hook_preprocess_hook().
 */
 function _link_to_modal_image(&$variables) {

  foreach ($variables['items'] as $i => $image) {

    $file_id = $variables['items'][$i]['content']['#item']->getValue()['target_id'];
    $img_full_url = _get_media_url_from_file_id($file_id, 'full_width');
    $variables['items'][$i]['content']['#url'] = $img_full_url;

  }

}
```


## Récupérer l'URL d'un media

On connait l'id du media (`$media_id = $node->get('field_panoramic')->getValue()[0]['target_id'];`)

```php
use Drupal\media\Entity\Media;
use Drupal\file\Entity\File;
use Drupal\image\Entity\ImageStyle;

/**
 * Get media URL from its id.
 * @param $media_id - Media id
 * @param $style - Image style
 *
 * @return bool|string - false | Media URL
 */
function _get_media_url_from_id($media_id, $style = FALSE) {

  if (!$media_id) {
    return false;
  }

  $media = Media::load($media_id);
  $media_field = $media->get('field_media_image')->first()->getValue();

  $file = File::load($media_field['target_id']);
  if (!empty($file)) {
    $file_uri = $file->getFileUri();

    if ($style) {
      $file_url = ImageStyle::load($style)->buildUrl($file_uri);
    } else {
      $file_url = file_create_url($file_uri);
    }

  }

  return $file_url;
}
```

```php
$media_url = _get_media_url_from_id($media_id);
```