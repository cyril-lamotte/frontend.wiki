
## Afficher une image

```php
// Get image
$img = theme_image(array(
  'path' => path_to_theme() .'/assets/img/image.png',
  'alt'  => t('Lorem ipsum'),
  'title'  => t('Lorem ipsum')
));

print $img;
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
