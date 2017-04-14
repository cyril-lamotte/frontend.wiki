
* [Optimiser les selecteurs](https://learn.jquery.com/performance/optimize-selectors/)



## Version de jQuery

```js
// Get jQuery current version
jQuery.fn.jquery
```

## Evènement `live`

```js
$(document).on('click', '.my-button', function() {
  // Code
});
```

> Attention si un `stopPropagation()` est présent, ça ne fonctionnera pas. (Possibilité d'utiliser un autre évènement comme `mouseup`)
