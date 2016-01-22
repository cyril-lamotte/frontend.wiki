## Theme function

> 1. Créer une fonction `hook_theme()` dans `template.php`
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





## Hooks

```php
// Alter Form user login block
theme_form_user_login_block_alter(&$form, &$form_state, $form_id) {}
```

```php
// Alter locale links
theme_links__locale_block(&$vars) {}
```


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

### Modifier la liste des CSS

```php
/**
 * Implements hook_css_alter().
 * Remove CSS
 */
function theme_css_alter(&$css) {

  unset($css['sites/all/modules/contrib/ctools/css/modal.css']);
  unset($css['sites/all/modules/custom/distrib/modal_forms/css/modal_forms_popup.css']);

}
```


### Supprimer des balises dans le `head`

```php
/*
 * implements hook_html_head_ater
 */
function theme_html_head_alter(&$head_elements) {

  // Supprimer tag meta generator
  unset($head_elements['system_meta_generator']); // Tag généré par Drupal
  unset($head_elements['metatag_generator_0']);   // Tag généré par le module metatag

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

## Afficher le formulaire de recherche

> Note : Tous les utilisateurs doivent avoir la permission "Utiliser la recherche" /fr#overlay=fr/admin/people/permissions

```php
// Display search form
$block = module_invoke('search', 'block_view');
print render($block['content']);
```


### Afficher un `<button>` à la place d'un `input`

```php

/**
 * Implements hook_form_alter().
 */
function cdc_form_alter(array &$form, array &$form_state = array(), $form_id = NULL) {

  if ($form_id) {

    switch ($form_id) {

      case 'user_login':
      case 'user_login_block':
        $form['name']['#attributes']['placeholder'] = t( 'Username' );
        $form['pass']['#attributes']['placeholder'] = t( 'Password' );
        break;

      case 'search_block_form':

    // Display a <button> instead of an <input>

        // Search image
        $searchImg = theme_image(array(
          'path' => drupal_get_path('theme', 'theme-name') . '/assets/images/icons/search.png',
          'alt' => t('Search'),
          'title' => t('Search'),
          'attributes' => array(),
        ));

        // Insert <img> into the button
        $form['actions']['submit']['#value'] = $searchImg;

        // Initial submit must be in the code to work, hide it with CSS
        $form['actions']['submit']['#attributes']['class'][] = 'display-none';


        $form['actions']['button'] = array('#type' => 'item',
          '#prefix' => '<button type="submit" id="form-search-submit" name="op" class="form-submit">',
          '#suffix' => '</button>',
          '#markup' => '<span>'. t('Ok') .'</span>'
        );

    }
  }
}


```

## Insert CSS

```php
drupal_add_css('http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700', array('type' => 'external'));
```


## Style des onglets

> [_tabs.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/drupal/_tabs.scss)


