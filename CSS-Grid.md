## Ressources

* [CSS Grid playground](https://mozilladevelopers.github.io/playground/)

## Syntaxe

```scss
div {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  grid-gap: 1rem; // Goutière.
}

// 1ère cellule (ligne 1, colonne 1).
.item {
  grid-row: 1 / 2;
  grid-column: 1 / 2;
}
```

> fr = fraction de l'espace restant

> repeat(x, y) : Fonction pour répéter des valeurs (ici 12 fractions)
