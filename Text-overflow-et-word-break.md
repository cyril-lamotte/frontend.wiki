## Ajouter "..." à la fin d'un texte coupé.

```css
.text {
  display: block;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

> Note : Fonctionne uniquement avec un texte sur 1 seule ligne.


> Pour du multiligne (Edge 17+) : [Line-clamp](https://codepen.io/cyril-lamotte/pen/zYOrVaK)


## Forcer les césures uniquement sur les mots trop longs.

```css
.text {
  word-break: break-all;
  overflow-wrap: break-word;
}
```

> [Compatibilité](https://caniuse.com/#search=overflow-w)


> [MDN overflow-wrap](https://developer.mozilla.org/fr/docs/Web/CSS/overflow-wrap)
