## Ordre d'inclusion

```php
/**
 * Implements hook_js_alter().
 * Change JS inclusion order
 */
function template_js_alter(&$javascript) {

  // Modernizr should be the first loaded script
  $javascript[path_to_theme() .'/assets/js/lib/modernizr.js']['group'] = -500;

  // Move JS to bottom for frontend performances
  $javascript['//netdna.bootstrapcdn.com/bootstrap/3.0.2/js/bootstrap.js']['scope'] = 'footer';
  $javascript[path_to_theme() .'/assets/js/app.js']['scope'] = 'footer';
  $javascript[path_to_theme() .'/assets/js/app.ui.js']['scope'] = 'footer';
  $javascript[path_to_theme() .'/assets/js/domready.js']['scope'] = 'footer';

}
```

## Insérer un JavaScript à partir d'un template

```php
  // Add JS for frontpage
  if( ($is_front) ) {
    drupal_add_js( path_to_theme() .'/assets/js/domready-home.js', array(
      'scope' => 'footer',
      'group' => '100'
    ));
  }
```