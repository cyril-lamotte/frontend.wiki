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