> 1. Créer une fonction `mytheme_theme()` dans `template.php`
2. créer les fichiers `*.tpl.php` associés
3. Afficher avec `<?php print theme('template-name'); ?>`

```php
/**
  * Themes listing
  */
function theme_theme($existing, $type, $theme, $path) {

  return array(

    'skip-links' => array(
      'template'  => 'templates/components/skip-links',
      'variables' => array()
    ),

    'header' => array(
      'template'  => 'templates/components/header',
      'variables' => array('home')
    ),

    'logo' => array(
      'template'  => 'templates/components/logo',
      'variables' => array()
    ),

    'footer' => array(
      'template'  => 'templates/components/footer',
      'variables' => array()
    ),

    'back-to-top' => array(
      'template'  => 'templates/components/back-to-top',
      'variables' => array()
    ),

    'print' => array(
      'template'  => 'templates/components/print',
      'variables' => array()
    ),

  );

}
```
