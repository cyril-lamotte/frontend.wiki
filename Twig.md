# Ressources

* [Documentation (officielle)](http://twig.sensiolabs.org/doc/2.x/)
* [Extension des templates](http://twig.sensiolabs.org/doc/2.x/tags/extends.html)
* [Striptags](https://twig.symfony.com/doc/2.x/filters/striptags.html)
* [Attributes](https://www.drupal.org/docs/8/theming-drupal-8/using-attributes-in-templates)

# Snippets

## Attributs

```twig
{# Ajouter un attribut #}
<div{{ attributes.setAttribute('id', 'myID') }}></div>

{# Supprimer un attribut #}
<div{{ attributes.removeAttribute('id') }}></div>

{# Ajouter/supprimer une class #}
<div{{ attributes.addClass(classes).removeClass('green') }}></div>
```

## Supprimer les espaces

```twig
{% spaceless %}
<div>
  <strong>foo</strong>
</div>
{% endspaceless %}
{# output will be <div><strong>foo</strong></div> #}
```


## Variable dans un template twig

```php
// hook_preprocess_page
$variables['page']['foo'] = 'bar';
```

```twig
{# page.html.twig #}
{{ page.foo }}
```


## Afficher ou masquer un champ

```twig
{{ content|without('field_image') }}
{{ content.field_image }}
```

## Afficher le résumé d'un node

```twig
{{ content.body['#object'].body.summary }}
```

## Traduction

```twig
{{ 'Translate this'|t }} // Traduction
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

## Afficher la date courante

```twig
{{ "now"|date("Y") }}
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

## Tester si un champ est présent

```twig
{% if content.field_name|render %}OK{% endif %}>
```

## Tester si un champ est vide

```twig
{% set body_markup = content.body|render %}
{% if body_markup|remove_html_comments|trim is not empty %}
  <details>
    <summary>More Information</summary>
    {{ body_markup }}
  </details>
{% endif %}
```


# Extends

Parfois, le nom du template ne suffit pas (:question:), il faut utiliser : @nom_du_theme/path/file.html.twig

```twig
{% extends "@mmh/field/basics/field-basic.html.twig" %}
```


# Debug Twig

> [[Configuration de Drupal 8 pour développer]]

```twig
{{ dump() }}
{{ kint() }} {# Si devel est activé #}
```