```php
/**
 * Implements hook_js_alter().
 * Change JS inclusion order & position
 */
function theme_pad_js_alter(&$javascript) {

  $theme_path = drupal_get_path('theme', 'ademe_pad');


  // Modernizr should be the first loaded script
  $javascript[$theme_path .'/assets/js/lib/modernizr.js']['group'] = -500;


  // Move scripts to the footer for better performances
  $scriptsFooter = array(
    $theme_path .'/assets/js/plugins/dev/jquery.equalize.js',
    $theme_path .'/assets/js/plugins/contrib/position.min.js',
    $theme_path .'/assets/js/plugins/contrib/jquery.colorbox-min.js',
    $theme_path .'/assets/js/plugins/dev/jquery.dropDownNav.js',
    $theme_path .'/assets/js/plugins/dev/jquery.popPanel.js',
    $theme_path .'/assets/js/plugins/dev/jquery.togglePanel.js',
    $theme_path .'/assets/js/app.init.js',
    $theme_path .'/assets/js/app.responsive.js',
    $theme_path .'/assets/js/app.ui.js',
    $theme_path .'/assets/js/app.ui.utils.js',
    $theme_path .'/assets/js/app.domready.js'
  );

  foreach ($scriptsFooter as $path) {
    if (isset($javascript[$path])) {
      $javascript[$path]['scope'] = 'footer';
    }
  }

  //var_dump($javascript);
}
```