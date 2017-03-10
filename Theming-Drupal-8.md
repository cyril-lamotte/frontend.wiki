* [[twig]]

```bash
drush cr # Vider le cache
```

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


## Afficher un block

```php
$menu = \Drupal\block\Entity\Block::load('main_menu_block');
$variables['mainmenu'] = \Drupal::entityTypeManager()
  ->getViewBuilder('block')
  ->view($menu);
```

```twig
{{ mainmenu }}
```
