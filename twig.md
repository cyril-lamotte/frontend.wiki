## Vider les caches pour que les modifications soient prisent en compte.

> [Désactiver le cache twig et activer le debug](https://www.drupal.org/node/2598914)

## Debug twig

```
{{ dump() }}
{{ kint() }} // Si devel est activé
```


# Utilisation

## Variable dans un template twig

```php
// hook_preprocess_page
$variables['page']['foo'] = 'bar';
```

```html
// page.html.twig
{{ page.foo }}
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

## Chemin absolu

```
{{ base_path ~ directory }}/image.jpg
```

> base_path peut ne pas exister, passer alors la variable via un preprocess :

```php
function theme_preprocess(&$variables, $hook) {
  $variables['base_path'] = base_path();
}
```