```php
/**
 * Implements hook_css_alter().
 * Remove CSS
 */
function ademe_pad_css_alter(&$css) {

  $unset = array(
    'modules/system/system.menus.css',
    'modules/system/system.theme.css',
    'sites/all/modules/contrib/asset/css/assets.css'
  );


  foreach ($unset as $path) {
    if (isset($css[$path])) {
      unset( $css[$path] );
    }
  }

  //var_dump($css);
}
```