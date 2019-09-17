## Comment créer un menu burger

> Avec cette technique, l'HTML des menus est dupliqué dans la page.

1. Créer les blocs des menus qui apparaissent dans le burger dans `Structure > Mise en page des blocs > > Placer un bloc > Puis rechercher le menu à afficher`

2. Ajouter le bouton burger et le menu spécifique dans `region--header.html.twig`

> Dans les twig de régions, `content` peut être décomposé avec la notation suivante :

```twig
{{ elements.main_menu_burger }}
```