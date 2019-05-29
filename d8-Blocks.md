## Afficher un block

### Theme file

```php
/**
 * Get block view.
 * @param $block_id
 */
function _get_block_view($block_id) {

  $block = \Drupal\block\Entity\Block::load($block_id);
  return \Drupal::entityTypeManager()
    ->getViewBuilder('block')
    ->view($block);

}
```

### Obtenir le rendu d'un bloc dans une variable

```php
$variables['variable_name'] = _get_block_view('block_id');
```

```twig
{{ variable_name }}
```

