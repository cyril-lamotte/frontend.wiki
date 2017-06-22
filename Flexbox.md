* [CanIUse : Flexbox](http://caniuse.com/flexbox)
* [A complete guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)



```scss
// Wrapper.
.container {
  display: flex;
  flex-flow: row wrap; // En ligne + autorise à aller à la ligne.
  justify-content: space-between;
  align-items: center;
  align-content: flex-start;
}

.item {
  width: 48%;
  align-self: stretch;
}
```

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
