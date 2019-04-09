
## Afficher une image depuis un twig

```php
/**
 * Implements hook_preprocess().
 */
function mytheme_preprocess(&$variables) {

  // Pass the active theme path to the theme.
  // {{ theme_path }} is accessible in twigs.
  $theme_name = \Drupal::theme()->getActiveTheme()->getName();
  $variables['theme_path'] = base_path() . drupal_get_path('theme', $theme_name);

}
```

```twig
<img src="{{ theme_path }}/assets/img/image.svg" [...] />
```


## Récupérer l'url d'une image stylée

```php
use Drupal\file\Entity\File;
use Drupal\image\Entity\ImageStyle;

// Get image styled URL.
$image = \Drupal\file\Entity\File::load($elu->field_image->target_id);
$file_uri = $image->getFileUri();
$file_url = ImageStyle::load('elu_large')->buildUrl($file_uri);
$variables['image_url'] = $file_url;
```