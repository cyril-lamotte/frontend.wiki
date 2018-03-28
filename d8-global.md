
```php
// Get theme path.
drupal_get_path('theme', 'theme-name');

// Get active theme.
$theme_name = \Drupal::theme()->getActiveTheme()->getName();

// Is logged ?
if (\Drupal::currentUser()->isAuthenticated()) {...}
```

```twig
{# Image link #}
{{ base_path ~ directory }}/img/image.jpg
```
