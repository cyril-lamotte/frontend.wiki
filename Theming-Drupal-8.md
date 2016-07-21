
## Variable dans un template twig

```php
// hook_preprocess_page
$variables['page']['foo'] = 'bar';
```

```twig
// page.html.twig
{{ foo }}
```