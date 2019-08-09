* [CanIUse : Flexbox](http://caniuse.com/flexbox)
* [MDN - Basic concepts](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox)
* [A complete guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* *[Demo codepen](https://codepen.io/cyril-lamotte/pen/ypXzry)*

```scss
.container {
  display: flex; // Aussi 'inline-flex'.
  flex-flow: row wrap; // row | column + autorise à aller à la ligne (sinon "nowrap")
  justify-content: space-between; // flex-start | flex-end | center | space-between | space-around | space-evenly
  align-items: center; // flex-start | flex-end | center | baseline | stretch
  align-content: flex-start; // flex-start | flex-end | center | space-between | space-around | stretch
}

.item {
  flex-basis: 25%;
  align-self: stretch;
}

// Par défaut.
.container {
  display: flex;
  //flex-direction: row;
  //flex-wrap: nowrap;
  //justify-content: flex-start;
  //align-items: stretch;
  //align-content: stretch;
}
```

> flex-flow = flex-direction + flex-wrap.

## Éviter l’agrandissement à cause d'un long contenu.

Ajouter min-width sur le flex-item.

```css
.flex-item {
  min-width: 0;
}
```


## Exemple 3 colonnes sur 1 ligne

```scss
.flex--3 {
  display: flex;
  flex-flow: row nowrap;
  justify-content: space-between;

  > div {
    flex-basis: 31%;
  }
}
```

## CSS masonry with flexbox, :nth-child(), and order

Une hauteur doit être spécifiée.

> https://tobiasahlin.com/blog/masonry-with-css/?utm_source=CSS-Weekly&utm_campaign=Issue-360&utm_medium=email



## IE11

IE11 ne gère pas correctement `flex-grow: 1` ET `flex-basis: auto`.



