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
