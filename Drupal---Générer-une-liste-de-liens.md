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