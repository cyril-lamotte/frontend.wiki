* [[twig]]


## Obtenir le chemin vers le thème

```php
drupal_get_path('theme','theme-name')
```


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

