> [Désactiver les cache twig](https://www.drupal.org/node/2598914)

## Debug twig

```
{{ dump() }}
{{ kint() }} // Si devel est activé
```


## Variable dans un template twig

```php
// hook_preprocess_page
$variables['page']['foo'] = 'bar';
```

```html
// page.html.twig
{{ foo }}
```

## Traduction

```
{{ 'Translate this'|t }}
```
