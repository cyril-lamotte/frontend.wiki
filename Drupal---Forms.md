`hook_form_alter`

```php
// Add class to all forms
$form['#attributes']['class'][] = 'form--'. $form['#form_id'];
```