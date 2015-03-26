* [Générer une liste de liens](Drupal   Générer une liste de liens)
* [Page 404](Drupal   Page 404)

## Hooks

```php
// Alter Form user login block
theme_form_user_login_block_alter(&$form, &$form_state, $form_id) {}
```

```php
// Alter locale links
theme_links__locale_block(&$vars) {}
```




## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)


##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array('attributes' => array('class' => 'nav-home', 'title' => 'Accueil')));
```

## Afficher un block

```php
// Display block 
$block = module_invoke('views', 'block_view', '[block-name]');
print render($block['content']);
```

## Afficher un menu

```php
// Display menu
$menu = menu_navigation_links('user-menu');
print theme('links__user_menu', array('links' => $menu, 'attributes' => array('class' => 'menu')));
```

ou 

```php
// Display menu
$menu_tree = menu_tree_output( menu_tree_all_data('menu-espace-personnel') );
print drupal_render($menu_tree);
```

## Afficher une image

```php
// Display image
$logoImg = theme_image(array(
  'path' => path_to_theme() .'/assets/img/image.png',
  'alt'  => t('Lorem ipsum'),
  'title'  => t('Lorem ipsum')
));

print l($logoImg, $base_url,
  array(
    'html' => true,
    'attributes' => array(
      'class' => 'nav-home'
    )
  )
);
```

## Afficher le formulaire de recherche

> Note : Tous les utilisateurs doivent avoir la permission "Utiliser la recherche" /fr#overlay=fr/admin/people/permissions

```php
// Display search form
$block = module_invoke('search', 'block_view');
print render($block['content']);

```


## template.php

```php
// Alter lists classes
function theme_preprocess_links(&$variables) {
  $variables['attributes']['class'] = array('lorem-ipsum');
}
```



```php
// Alter links
function theme_preprocess_link(&$variables) {
  $variables['options']['attributes']['class'] = array('lorem-ipsum');
}
```

```php
/* -----------------------------------------------------------------------------
   Block Locale
----------------------------------------------------------------------------- */

function theme_links__locale_block(&$vars) {

  // Add <abbr> tag
  foreach($vars['links'] as $language => $langInfo) {
    $vars['links'][$language]['title'] = sprintf('<abbr title="%s">%s</abbr>', $langInfo['language']->native, $langInfo['language']->language);
    $vars['links'][$language]['html'] = true;
  }

  $content = theme_links($vars);

  return $content;
}
```

### Afficher un `<button>` à la place d'un `input`

```php
  // Search form Block
  if ($form_id == 'search_block_form') {

    // Display a <button> instead of an <input>
    // Initial submit must be in the code to work, hide it with CSS
    $form['actions']['submit']['#attributes']['class'][] = 'display-none';
    $form['actions']['button'] = array('#type' => 'item',
      '#prefix' => '<button type="submit" id="form-search-submit" name="op" class="form-submit">',
      '#suffix' => '</button>',
      '#markup' => '<span>'. t('Ok') .'</span>'
    );

  }
```

## Insérer un CSS ou un JS

```php
drupal_add_css('http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700', array('type' => 'external'));
```

```php
  // Add JS for frontpage
  if( ($is_front) ) {
    drupal_add_js( path_to_theme() .'/assets/js/domready-home.js', array(
      'scope' => 'footer',
      'group' => '100'
    ));
  }
```


## Ordre des JS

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



## Style des onglets

> [_admin-tabs.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/ui/drupal/_admin-tabs.scss)



## Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)


