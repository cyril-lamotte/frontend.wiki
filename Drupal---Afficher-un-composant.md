
## Région

```php
<?php
  // Display "top" region
  print render($page['top']);
?>
```


## Block

```php
// Display block 
$block = module_invoke('views', 'block_view', '[block-name]');
print render($block['content']);
```


##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array('attributes' => array('class' => 'nav-home', 'title' => 'Accueil')));
```



## Image

```php
// Display image
$logoImg = theme_image(array(
  'path' => path_to_theme() .'/assets/img/image.png',
  'alt'  => t('Lorem ipsum'),
  'title'  => t('Lorem ipsum')
));

print l($logoImg, $base_url,
  array(
    'html' => true,
    'attributes' => array(
      'class' => 'nav-home'
    )
  )
);
```



