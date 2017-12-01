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

## Tester le nom du champ

```php
if ($variables['field_name'] == 'field_group_news_button') {
}
```

## Ajouter une classe sur un champ.

```php
// Add 'btn' class.
$variables['items'][0]['content']['#attributes']['class'][] = 'btn';
```

## Wrapper le contenu d'un champ

```php
// Wrap content.
$variables['items'][0]['content']['#title'] = Drupal\Core\Render\Markup::create('<span>' . $variables['items'][0]['content']['#title'] . '</span>');
```