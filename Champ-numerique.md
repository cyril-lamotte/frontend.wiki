Les champs de type `<input type="number">` provoquent l'affichage de flèches pour incrémenter la valeur.
Pour masquer ces flèches, et profiter du clavier numérique sur mobile :

```css
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  display: none;
}

input[type='number'] {
  -moz-appearance: textfield;
}

input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
}
```

> En cas de problème, l'utilisation de `<input type="tel">` ne provoque pas l'affichage de flèche.

## `max-length`

L'attribut `max-length` ne fonctionne pas avec les champs number et tel.
A faire via javascript.


