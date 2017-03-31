## Ressources

* [Gérer les CSS et JS avec les libraries](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)
* [[twig]]
* [Drush](d8-Drush)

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


## Templates

* [Blocks](d8-Blocks)


```php
// Disable CSS & JS minification.
$config['system.performance']['css']['preprocess'] = 0;
$config['system.performance']['js']['preprocess'] = 0;
```


## Obtenir le chemin vers le thème

```php
drupal_get_path('theme', 'theme-name');
```

## Logo PNG

Le logo par défaut est `logo.svg`, un fichier de config peut être créé (https://www.drupal.org/node/2410787) (à faire avant l'installation du thème (ou désinstaller et réinstaller))

