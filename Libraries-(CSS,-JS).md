## Définir une _library_

```yml
librairy-name:
  version: 1.x
  css:
    theme:
      assets/css/filename.css: {}
      assets/css/print.css: { media: print }
```

> Note : Le mot-clé _theme_ défini le poids (parmi base, layout, component, state et theme) (plus sur [Defining a library](https://www.drupal.org/docs/8/creating-custom-modules/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-module#library))


## Attacher une _library_

...à un template twig :

```twig
{{ attach_library('theme-name/library-name') }}
```

...ou via un preprocess :

```php
function THEME_preprocess_HOOK(&$variables) {
  $variables['#attached']['library'][] = 'theme-name/library-name';
}
```

## Supprimer les CSS du thème de base

Dans `info.yml`

```yml
libraries-override:
  classy/base:
    css:
      component:
        css/components/menu.css: false
```

## Ressources

* [Gérer les CSS et JS avec les libraries](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)
* [JS API & behaviors](https://www.drupal.org/node/2269515)
