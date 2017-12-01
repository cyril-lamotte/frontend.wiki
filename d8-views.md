## Preprocess fields

```php
function theme_preprocess_views_view_fields(&$variables) {
  
  // Get fields names.
  kint(array_keys($variables['fields']));

  // Update wrapper ('' = remove) .
  $variables['fields']['title']->wrapper_element = '';

  // Update tag.
  $variables['fields']['title']->element_type = 'h3';

  // Add classes.
  $attributes['class'][] = 'last-news-title';
  $variables['fields']['title']->element_attributes = new Attribute($attributes);

}
```

> [function template_preprocess_views_view_fields](https://api.drupal.org/api/drupal/core%21modules%21views%21views.theme.inc/function/template_preprocess_views_view_fields/8.4.x)