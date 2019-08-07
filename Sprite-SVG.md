
> [Comment travailler avec des icônes en SVG](https://la-cascade.io/comment-travailler-avec-des-icones-en-svg/)

## Edition des SVG

- Dans Inkscape, ajouter des marges de 0.5 autour des icones pour pallier à l'anticrénelage des navigateurs.
- Supprimer les attribut `fill` si besoin (ils empèchent la surcharge en CSS).
- Sauvegarder en faisant Enregistrer sous > SVG Optimisé puis cocher Supprimer les métadonnées, commentaires...

## HTML

```html
<svg class="icon icon--map-marker" viewBox="0 0 16 21">
  <use xlink:href="assets/img/svg-sprites.svg#map-marker" />
</svg>
```

> Masquer pour les lecteur d'écran avec `<svg [..] aria-hidden="true>`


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

