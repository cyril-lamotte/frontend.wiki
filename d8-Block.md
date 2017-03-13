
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