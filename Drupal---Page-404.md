Personnaliser les templates avec `page--404.tpl.php` et/ou avec une fonction (ex: `theme_preprocess_html` ou `theme_preprocess_node`)

```php
  // Add class for 404 & 403 pages.
  $header = drupal_get_http_header('status');
  if( in_array($header, array('404 Not Found', '403 Forbidden') ) ) {
    $vars['classes_array'][] = 'page-error';
  }
```

> Attention au `$var` ou `$variable` selon le contexte.