* [[twig]]

* [[d8 Block]]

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

### Theme file

```php
/**
 * Get block view.
 * @param $block_id
 */
function _theme_get_block_view($block_id) {

  $block = \Drupal\block\Entity\Block::load($block_id);
  return \Drupal::entityTypeManager()
    ->getViewBuilder('block')
    ->view($block);

}
```

### Preprocess function

```php
$variables['variable_name'] = _mucem_get_block_view('block_id');
```

### Template

```twig
{{ variable_name }}
```