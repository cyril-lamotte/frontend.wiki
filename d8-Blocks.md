## Preprocess

```php
/**
 * Implements hook_preprocess_HOOK().
 */
function theme_preprocess_block__plugin_id(&$variables) {

  $block = $variables['elements'];
  $style = $block['content']['field_color'][0]['#markup'] ?? FALSE;

  if ($style) {
    $variables['style'] = 'style-' . Html::getClass($style);
  }

}
```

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

