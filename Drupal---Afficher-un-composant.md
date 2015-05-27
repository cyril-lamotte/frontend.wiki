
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

## Menu

```php
// Display menu
$menu_tree = menu_tree_output( menu_tree_all_data('menu-espace-personnel') );
print drupal_render($menu_tree);
```


##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array('attributes' => array('class' => 'nav-home', 'title' => 'Accueil')));
```



## Afficher une image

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



