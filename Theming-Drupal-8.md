## Ressources

* [Theming Drupal 8 (officiel)](https://www.drupal.org/docs/8/theming)
* [Support de formation drupal 8](http://formations.happyculture.coop/support-formation-d8/)
* [Coding standards](https://www.drupal.org/docs/develop/standards)

## Les bases

* [[Configuration de Drupal 8 pour développer]]
* [Drush](d8-Drush)
* [[Libraries (CSS & JS)]]
* [[Twig]]
* [Créer un theme](d8---Créer-un-theme)


## Templates

* [Blocks](d8-Blocks)

## Utile

```php
// Get theme path.
drupal_get_path('theme', 'theme-name');

// Get active theme.
$theme_name = \Drupal::theme()->getActiveTheme()->getName();

// Is logged ?
if (\Drupal::currentUser()->isAuthenticated()) {...}

// Attach library
$variables['#attached']['library'][] = "THEME/LIBRARY";
```

