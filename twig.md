> [Désactiver le cache twig](https://www.drupal.org/node/2598914)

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


## Masquer un champ

```
{{ content|without('field_image') }}
```

## Afficher un champ

```
{{ content.field_image }}
```

## Afficher le résumé d'un node

```
content.body['#object'].body.summary
```

## Traduction

```
{{ 'Translate this'|t }}
```
