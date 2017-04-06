> Drupal 7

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


## JavaScript

```js
// Déclaration d'une fonction "MA_FONCTION"
Drupal.theme.prototype.MA_FONCTION = function(arg1, arg2) {
  ...
}

// Exécution de "MA_FONCTION"
Drupal.theme('MA_FONCTION', 10, 'lorem ipsum');
```

## Path du thème

```js
  // Récupérer le chemin du thème
  window.themePath = '';

  if ( typeof Drupal != "undefined" )
    window.themePath = Drupal.settings.basePath + Drupal.settings.pathToTheme;
```

```php
/**
  * implements hook_preprocess_page
  */
function cdc_preprocess_page(&$variables) {

  // Pass the theme path to javascript
  drupal_add_js('jQuery.extend(Drupal.settings, { "pathToTheme": "' . path_to_theme() . '" });', 'inline');

}
```


## Erreur _admin_menu.js_

Une erreur JS se présente avec les version de jQuery n'incluant pas `$.browser`, remplacer la ligne par la suivante :

```js
if (navigator.appName == 'Microsoft Internet Explorer' && navigator.userAgent.match(/msie 6/i)) {
```
