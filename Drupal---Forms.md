* [Definitive guide - Forms](http://themery.com/dgd7/advanced-theming/forms)

```php
/**
 * Forms alter
 */
function mytheme_form_alter(&$form, &$form_state, $form_id){

  // Add class to all forms
  $form['#attributes']['class'][] = 'form--'. $form['#form_id'];

}
```