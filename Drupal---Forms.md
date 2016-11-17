* [Definitive guide - Forms](http://themery.com/dgd7/advanced-theming/forms)

```php
/**
 * Forms alter
 */
function mytheme_form_alter(&$form, &$form_state, $form_id){

  // Add class to all forms
  $form['#attributes']['class'][] = 'form--'. drupal_html_class($form['#form_id']);

}
```

## Ajouter une zone HTML

```html
$form['title_coords']['#markup'] = '<h2 class="coords-title">' . t('Coordonnées et adresse de livraison') . '</h2>';
```