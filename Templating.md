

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


## Insert CSS

```php
drupal_add_css('http://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700', array('type' => 'external'));
```


## Style des onglets

> [_tabs.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/drupal/_tabs.scss)


