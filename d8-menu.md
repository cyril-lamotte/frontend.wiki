
## Ajouter un span et attributs dans les liens de menu

```twig
{# menu.html.twig #}
{% set link_text %}<span class="visually-hidden">{{ item.title }}</span>{% endset %}
{{ link(link_text, item.url, item.attributes.setAttribute('title', 'Suivez-nous sur ' ~ item.title)) }}
```

## Récupérer le title (champ description)

```twig
{{ item.original_link.getDescription() }}
```

## Retirer le lien

Dans le champ de l'URL insérer `route:<nolink>`.

