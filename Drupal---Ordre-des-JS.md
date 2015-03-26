```php
function template_js_alter(&$javascript) {

  // Modernizr should be the first loaded script
  $javascript[path_to_theme() .'/assets/js/lib/modernizr.js']['group'] = -500;

  // Move JS to bottom for frontend performances
  $javascript[path_to_theme() .'/assets/js/plugins/jquery.flexslider-min.js']['scope'] = 'footer';
  $javascript[path_to_theme() .'/assets/js/functions.js']['scope'] = 'footer';
  $javascript[path_to_theme() .'/assets/js/domready.js']['scope'] = 'footer';

}
```