
## Afficher une image

```php
// Get image
$img = theme_image(array(
  'path' => path_to_theme() . '/assets/img/image.png',
  'alt'  => t('Lorem ipsum'),
  'title'  => t('Lorem ipsum'),
  'attributes'  => array(),
));

print $img;
```

## Appliquer un style d'image

```php
// Image style "medium"
$image = theme('image_style', array( 'path' =>  $img_uri, 'style_name' => 'medium'));
```

```php
// Get image styled's path
print image_style_url('medium', $img_uri_);
```


## Image + lien

```php
// Image + link
print l($img, $base_url,
  array(
    'html' => true,
    'attributes' => array(
      'class' => 'exemple'
    )
  )
);
```
