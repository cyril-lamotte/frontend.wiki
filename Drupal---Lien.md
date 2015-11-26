##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array(
  'attributes' => array(
    'class' => 'nav-home',
    'title' => 'Accueil',
    'target'=>'_blank'
    )
  )
);
```

> [Lien image](https://github.com/cyril-lamotte/frontend/wiki/Drupal---Image#image--lien)

## Liste de liens

```php
// Create list
$items[] = l(t('Create new account'), 'user/register');
$items[] = l(t('Request new password'), 'user/password');

$listVars = array(
  'items' => $items,
  'title' => null,
  'type' => 'ul',
  'attributes' => array()
);

// Custom user block links
$form['links']['#markup'] = theme_item_list( $listVars );
```