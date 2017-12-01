## Preprocess fields

```php
function theme_preprocess_views_view_fields(&$variables) {
  
  // Shortcuts.
  $fields = $variables['fields'];
  $view = $variables['view'];

  // Get view's id.
  $viewId = Html::cleanCssIdentifier($view->id());

  // Get fields names.
  kint(array_keys($fields));


  // Update wrapper ('' = remove) .
  $fields['title']->wrapper_element = '';

  // Update tag.
  $fields['title']->element_type = 'h3';

  // Add classes.
  $attributes['class'] = array('new-class');
  $fields['title']->element_attributes = new Attribute($attributes);

}
```

> [function template_preprocess_views_view_fields](https://api.drupal.org/api/drupal/core%21modules%21views%21views.theme.inc/function/template_preprocess_views_view_fields/8.4.x)