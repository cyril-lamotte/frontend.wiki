```php
/*
 * implements hook_preprocess_html
 */
function actionpublique_preprocess_html(&$vars) {

  // Add viewport metatag
  $meta = array(
   '#tag' => 'meta',
   '#attributes' => array(
     'name' => 'viewport',
     'content' => 'initial-scale=1.0',
   )
  );

  drupal_add_html_head($meta, 'viewport');


  // Add format-detection metatag
  $meta = array(
   '#tag' => 'meta',
   '#attributes' => array(
     'name' => 'format-detection',
     'content' => 'telephone=no',
   )
  );

  drupal_add_html_head($meta, 'format-detection');

}
```