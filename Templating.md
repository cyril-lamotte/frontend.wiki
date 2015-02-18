## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)


##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array('attributes' => array('class' => 'nav-home', 'title' => 'Accueil')));
```


## Afficher un block

```php
// Display block 
$block = module_invoke('views', 'block_view', '[block-name]');
print render($block['content']);


// Display search form
$block = module_invoke('search', 'block_view', 'search');
print render($block['content']);

```


## template.php

```php
// Alter lists classes
function theme_preprocess_links(&$variables) {
  $variables['attributes']['class'] = array('lorem-ipsum');
}
```

```php
// Alter links
function theme_preprocess_link(&$variables) {
  $variables['options']['attributes']['class'] = array('lorem-ipsum');
}
```

## Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)