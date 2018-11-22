## Récupérer l'ancre dans l'URL

```js
// Get URL anchor
var anchor = window.location.hash;
anchor = anchor.substring(1, anchor.length);


// Add hash in URL.
var hash = location.hash = 'anchor';
```

## Haut de page

> Afficher un bouton "Haut de page" dès que l’utilisateur a fait défilé la fenêtre sur une distance donnée.

```html
<a id="top" name="top">&nbsp;</a>` ou `<div id="top">[...]</div>
```

> L'ancre vide ne fonctionne pas sur iPad

> [Plugin `Back to top`](https://github.com/cyril-lamotte/frontend/tree/master/boilerplate/plugins/custom/jquery.back-to-top)
