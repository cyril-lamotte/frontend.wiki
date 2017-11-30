## Preprocess

```php
/**
 * Implements template_preprocess_field()
 */
function theme_preprocess_field(&$variables, $hook) {

  // Add field & field_name classes.
  $variables['attributes']['class'][] = 'field';
  $variables['attributes']['class'][] = $variables['field_name'];
  $variables['title_attributes']['class'][] = 'field__label';

}
```

## Ajouter une classe sur un champ.

```php
  // Add 'btn' class.
  if ($variables['field_name'] == 'field_group_news_button') {
    $variables['items'][0]['content']['#attributes']['class'][] = 'btn';
  }
```