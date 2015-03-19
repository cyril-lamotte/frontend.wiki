
> Créer page--404.tpl.php puis dans _template.php_

```php
function theme_preprocess_page(&$vars) {

  // 404
  $header = drupal_get_http_header("status");
  if( $header == "404 Not Found" ) {
    $vars['theme_hook_suggestions'][] = 'page__404';
  }

  // 403
  if($header == "403 Forbidden") {
    $vars['theme_hook_suggestions'][] = 'page__403';
  }

}
```