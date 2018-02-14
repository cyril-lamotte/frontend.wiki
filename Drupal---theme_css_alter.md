```php
/**
 * Implements hook_css_alter().
 * Remove CSS
 */
function mytheme_css_alter(&$css) {

  $unset = array(
    'modules/system/system.menus.css',
    'modules/system/system.theme.css',
  );


  foreach ($unset as $path) {
    if (isset($css[$path])) {
      unset( $css[$path] );
    }
  }

  //var_dump($css);
}
```

## Ajouter une CSS sur une page particulière

```php
// hook_preprocess_page.
$theme_path = drupal_get_path('theme', 'my_theme');
if (drupal_is_front_page()) {
  // Add CSS for front page.
  drupal_add_css($theme_path . '/css/home.css');
}
```