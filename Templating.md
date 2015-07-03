## Snippets

* [Générer une liste de liens](Drupal---Générer une liste de liens)
* [Page 404](Drupal---Page 404)
* [JavaScript](Drupal---JavaScript)
* [Afficher un composant](Drupal---Afficher un composant)
* [Meta](Drupal---Meta)

## Récupérer le chemin du sous-thème

```php
drupal_get_path('theme', 'my_theme')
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

## Afficher le formulaire de recherche

> Note : Tous les utilisateurs doivent avoir la permission "Utiliser la recherche" /fr#overlay=fr/admin/people/permissions

```php
// Display search form
$block = module_invoke('search', 'block_view');
print render($block['content']);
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

## Insert CSS

```php
drupal_add_css('http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700', array('type' => 'external'));
```


## Style des onglets

> [_tabs.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/drupal/_tabs.scss)



## Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)
* [Styleguide](https://www.drupal.org/documentation/modules/styleguide)