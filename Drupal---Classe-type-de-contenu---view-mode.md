```php
/**
  * Implements hook_preprocess_node
  */
function mytheme_preprocess_node(&$variables) {

  // Add class with type & view-mode
  $variables['classes_array'][] = sprintf('node-%s--%s', drupal_clean_css_identifier($variables['type']), $variables['view_mode']);

}
```