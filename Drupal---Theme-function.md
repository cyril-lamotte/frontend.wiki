> 1. Créer une fonction `mytheme_theme()` dans `template.php`
2. créer les fichiers `*.tpl.php` associés
3. Afficher avec `<?php print theme('template-name'); ?>`

```php
/**
  * Themes listing
  */
function theme_theme($existing, $type, $theme, $path) {

  return array(

    'header' => array(
      'template'  => 'templates/components/header',
      'variables' => array('home')
    ),

    'footer' => array(
      'template'  => 'templates/components/footer',
      'variables' => array()
    ),

    'back-to-top' => array(
      'template'  => 'templates/components/back-to-top',
      'variables' => array()
    ),

    'logo' => array(
      'template'  => 'templates/components/logo',
      'variables' => array('logo' => theme_get_setting('logo') )
    ),

    'text-tools' => array(
      'template'  => 'templates/components/text-tools',
      'variables' => array()
    ),

    'skip-links' => array(
      'template'  => 'templates/components/skip-links',
      'variables' => array()
    ),
  );

}
```
