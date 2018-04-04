
> Un template `back-to-top.html.twig` est créé.

## Déclarer le template

```php
/**
 * Implements hook_theme().
 */
function <theme>_theme($existing, $type, $theme, $path) {

  $theme = [];

  $theme['back_to_top'] = [
    'variables' => [],
  ];

  return $theme;
}
```

## Utiliser le template

```php
// hook_preprocess_page.

// Back to top.
$back_to_top_theme = [
  '#theme' => 'back_to_top'
];

$variables['page']['back_to_top'] = drupal_render($back_to_top_theme);
```

## Appeler le template

```twig
{{ page.back_to_top }}
```