```php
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