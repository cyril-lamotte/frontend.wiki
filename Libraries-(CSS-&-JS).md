## Joindre une _library_

...à un template twig :

```twig
{{ attach_library('theme-name/library-name') }}
```

...ou via un preprocess :

```php
function THEME_preprocess_maintenance_page(&$variables) {
  $variables['#attached']['library'][] = 'theme-name/library-name';
}
```

## Ressources

* [Gérer les CSS et JS avec les libraries](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)
* [JS API & behaviors](https://www.drupal.org/node/2269515)
