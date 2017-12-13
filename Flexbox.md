* [CanIUse : Flexbox](http://caniuse.com/flexbox)
* [A complete guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)


```scss
.container {
  display: flex; // Aussi 'inline-flex'
  flex-flow: row wrap; // row | column + autorise à aller à la ligne (sinon "nowrap").
  justify-content: space-between;
  align-items: center;
  align-content: flex-start;
}

.item {
  width: 48%;
  align-self: stretch;
}
```

> flex-flow = flex-direction + flex-wrap.

## Exemple 3 colonnes sur 1 ligne

```scss
.flex--3 {
  display: flex;
  flex-flow: row nowrap;
  justify-content: space-between;

  > div {
    width: 31.9%;
  }
}
```
