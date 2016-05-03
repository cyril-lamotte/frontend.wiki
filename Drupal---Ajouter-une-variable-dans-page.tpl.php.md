```php
/**
 * Hide the page title on certain pages
 * Implements hook_preprocess_page().
 */
function mytheme_content_preprocess_page(&$vars){

  // Remove title on specified content types
  if (isset($vars['node']->type) && in_array($vars['node']->type, array('article', 'dossier'))) {
    $vars['page']['hide_title'] = TRUE;
  }
}
```