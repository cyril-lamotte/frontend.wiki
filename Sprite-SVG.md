
> [Comment travailler avec des icônes en SVG](https://la-cascade.io/comment-travailler-avec-des-icones-en-svg/)

> [Script pour voir le contenu d'un sprite SVG](https://css-tricks.com/a-snippet-to-see-all-svgs-in-a-sprite/)

## Édition des SVG

- Dans Inkscape, ajouter des marges de 0.5 autour des icones pour pallier à l'anticrénelage des navigateurs. (Propriétés du document / Page / Redimensionner la page au contenu / Mettre 0.5 dans toutes les directions / Ajuster)
- Supprimer les attribut `fill` si besoin (ils empèchent la surcharge en CSS).
- Sauvegarder en faisant Enregistrer sous > SVG Optimisé puis cocher Supprimer les métadonnées, commentaires...
- Pour supprimer les `transforms`, dégrouper puis regrouper si nécessaire.

## HTML

```html
<svg class="icon icon--map-marker" viewBox="0 0 16 21">
  <use href="assets/img/svg-sprites.svg#map-marker" />
</svg>
```

> Dans cet exemple c'est un sprite externe à la page, pour Edge / IE <= 12 il faut utiliser un sprite inline ou utiliser un polyfill (voir [Browser support for SVG symbol sprites](https://fvsch.com/svg-symbol-support/)).

> Masquer pour les lecteur d'écran avec `<svg [..] aria-hidden="true">`


## CSS

```scss
.icon {
  width: 1em;
  fill: currentColor;
  vertical-align: -0.15em; // Alignement with text.
  overflow: hidden; // FIX IE : Hide overflow.
}

// Custom styles.
.icon--map-marker {
  width: 32px;
  fill: gold;
  stroke: coral;
  stroke-width: 5%;
  stroke-linejoin: round;
}
```

## Stratégie de chargement

Précharger les SVG pour les performances :

```html
<link rel="preload" href="/path/to/sprite.svg" as="image">
```

Générer plusieurs sprites différents selon les usages :

- 1 contenant les icônes si sont affichés sur toutes les pages (header / footer).
- 1 contenant les autres icônes
- Sur des gros projets, regrouper des icônes pour des fonctionnalités spécifiques.
