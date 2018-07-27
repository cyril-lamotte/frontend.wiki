## Ressources

- [How to manipulate form in d8](https://www.foreach.be/blog/how-manipulate-forms-drupal-8)


## Suggestion de template pour les formulaires

```php
/**
 * Implements hook_theme_suggestions_alter.
 */
function <theme>_theme_suggestions_alter(array &$suggestions, array $variables) {

  if (isset($variables['element']) && isset($variables['element']['#type']) && $variables['element']['#type'] == 'form') {
    $original_theme_hook = $variables['theme_hook_original'];

    $suggestions[] = $original_theme_hook . '__' . str_replace('-', '_', $variables['element']['#id']);
  }

  return $suggestions;

}
```