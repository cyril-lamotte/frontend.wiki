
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

> Ce n'est pas possible d'appliquer un style d'image sur une image du thème (qui n'est pas dans le dossier `public`).

```php
use Drupal\file\Entity\File;
use Drupal\image\Entity\ImageStyle;

// Get image styled URL.
$image = \Drupal\file\Entity\File::load($elu->field_image->target_id);
$file_uri = $image->getFileUri();
$file_url = ImageStyle::load('elu_large')->buildUrl($file_uri);
$variables['image_url'] = $file_url;
```

## Rendre des images dans un container.

```php

$container = [
  'container' => [
    '#prefix' => '<div class="image-slider">',
    '#suffix' => '</div>',
  ]
];

// Get default images.
foreach(['silder-1-small.jpg', 'silder-2-small.jpg', 'silder-3-small.jpg'] as $img_name) {

  $image_url = BASE_THEME_PATH . '/assets/img/art/' . $img_name ;
  $image = [
    '#theme' => 'image',
    '#prefix' => '<div class="nursery__images-item image-slider__item">',
    '#suffix' => '</div>',
    '#attributes' => [
      'src' => $image_url,
      'alt' => ''
    ],
  ];

  $container['container'][$img_name] = $image;

}

$variables['content']['field_images'] = render($container);
```