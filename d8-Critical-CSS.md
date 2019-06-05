# Charger une CSS critique pour améliorer les performances

```php
function theme_preprocess_html(&$variables) {

  // Add critical css in head.
  $css_file = drupal_get_path('theme', 'my_theme') . '/assets/css/critical.css';
  $critical_css = file_get_contents($css_file);

  $variables['page']['#attached']['html_head'][] = [
    [
      '#tag' => 'style',
      '#value' => $critical_css,
      '#attributes' => [
        'media' => 'all',
        'data-critical-css' => 'true',
      ],
    ],
    'critical-css',
  ];
}
```