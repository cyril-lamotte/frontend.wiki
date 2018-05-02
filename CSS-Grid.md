## Ressources

* [CSS Grid playground](https://mozilladevelopers.github.io/playground/)
* [Demo sur Codepen](https://codepen.io/cyril-lamotte/pen/YLVOox)


## Syntaxe

```scss
div {
  display: grid;
  grid-template-columns: repeat(4, minmax(100px, 1fr));
  grid-auto-rows: 100px;
  grid-auto-flow: dense;
  grid-gap: 10px;
}

// 1ère cellule (ligne 1, colonne 1).
.item {
  grid-row: 1 / 2;
  grid-column: 1 / 2;
}

.item-1x2 {
  grid-row: span 2;
}

.item-2x2 {
  background-color: red;
  grid-column: span 2;
  grid-row: span 2;
}

```

> fr = fraction de l'espace restant

> repeat(x, y) : Fonction pour répéter des valeurs (ici 4 fractions)
