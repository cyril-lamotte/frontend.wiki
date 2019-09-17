## Get current user id

```php
/**
 * Implements hook_preprocess_hook.
 */
 function theme_preprocess(&$variables) {

  // Get current user id.
  $uid = \Drupal::currentUser()->id();
  $variables['uid'] = $uid;

}
```