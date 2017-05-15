* [CanIUse : Flexbox](http://caniuse.com/flexbox)
* [A complete guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)



```scss
// Wrapper.
.container {
  display: flex;
  flex-flow: row wrap; // En ligne et autorise à aller à la ligne.
  justify-content: space-between;
  align-items: center;
  align-content: flex-start;
}

.item {
  width: 48%;
  align-self: stretch;
}
```