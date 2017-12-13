# Ressources

* [Documentation (officielle)](http://twig.sensiolabs.org/doc/2.x/)
* [Extension des templates](http://twig.sensiolabs.org/doc/2.x/tags/extends.html)
* [Attributes](https://www.drupal.org/docs/8/theming-drupal-8/using-attributes-in-templates)

# Debug Twig

> [[Configuration de Drupal 8 pour développer]]

```twig
{{ dump() }}
{{ kint() }} {# Si devel est activé #}
```

# Utilisation

## Variable dans un template twig

```php
// hook_preprocess_page
$variables['page']['foo'] = 'bar';
```

```twig
{# page.html.twig #}
{{ page.foo }}
```


## Masquer un champ

```twig
{{ content|without('field_image') }}
```

## Afficher un champ

```twig
{{ content.field_image }}
```

## Afficher le résumé d'un node

```twig
content.body['#object'].body.summary
```

## Traduction

```twig
{{ 'Translate this'|t }}
```

## Chemin absolu

```twig
{{ base_path ~ directory }}/image.jpg
```

> base_path peut ne pas exister, passer alors la variable via un preprocess :

```php
function theme_preprocess(&$variables, $hook) {
  $variables['base_path'] = base_path();
}
```

## Récupérer le chemin du theme en JavaScript

```php
// template_preprocess_html

// Get theme path in JavaScript.
$variables['#attached']['drupalSettings']['path']['themeUrl'] = \Drupal::theme()->getActiveTheme()->getPath();
```

```js
console.log(drupalSettings.path.themeUrl);
```

## If

```twig
{% if slider_img_url %}<div class="slider__image" style="background-image: url('{{ slider_img_url }}');"</div>{% endif %}>
```