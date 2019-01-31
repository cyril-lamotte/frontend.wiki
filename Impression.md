## Impression : pour la planète !

L'impression des pages contenus est optimisé pour une **meilleur lisibilité sur papier** et pour une **économie de papier** & de couleurs.

- Les éléments inutiles sur papier (Formulaires, liens, menus...) sont masqués.
- Les textes sont passés en noir pour éviter le gaspillage des encres couleurs.
- Les caractères sont agrandis pour une meilleure lisibilité.
- Les textes sont passés dans une police "serif" (avec empattement) plus facile à lire sur papier.

## Forcer l'impression des backgrounds

> Webkit / Firefox uniquement, non-standard

```css
.logo {
  background-color: #000;
  -webkit-print-color-adjust: exact;
  color-adjust: exact;
}
```
