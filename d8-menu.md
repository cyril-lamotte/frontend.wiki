
## Ajouter un span dans les liens de menu

```twig
{# menu.html.twig #}
{% set link_text %}<span class="visually-hidden">{{ item.title }}</span>{% endset %}
{{ link(link_text, item.url) }}
```