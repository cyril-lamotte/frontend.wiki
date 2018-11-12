## Définir une _library_

```yml
library-name:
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
# Technique 1 :
libraries-override:
  classy/base: false

# Technique 2 :
libraries-override:
  classy/base:
    css:
      component:
        css/components/menu.css: false

# Technique 2 :
stylesheets-remove:
  - core/assets/vendor/jquery.ui/themes/base/theme.css
  - core/modules/system/css/components/align.module.css
  - core/assets/vendor/normalize-css/normalize.css
  - core/misc/normalize-fixes.css
```

## Ressources

* [Gérer les CSS et JS avec les libraries](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)
* [JS API & behaviors](https://www.drupal.org/node/2269515)
