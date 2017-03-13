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

Renseigner l'id du block et le nom de la variable twig à utiliser.

```php
$block = \Drupal\block\Entity\Block::load('block_id');
$variables['variable_name'] = \Drupal::entityTypeManager()
  ->getViewBuilder('block')
  ->view($block);
```

```twig
{{ variable_name }}
```

```php
/**
 * Get block view.
 * @param $block_id
 */
function _mucem_get_block_view($block_id) {

  $block = \Drupal\block\Entity\Block::load($block_id);
  return \Drupal::entityTypeManager()
    ->getViewBuilder('block')
    ->view($block);

}
```

```php
// Exemple :
$variables['languages'] = _mucem_get_block_view('languageswitcher');
```
