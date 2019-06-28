```js
var url = new URL(window.location.href);
var search_params = new URLSearchParams(url.search);
var myParam = search_params.get('my-param');
```

- [Récupérer les paramètres dans l'URL](https://codepen.io/cyril-lamotte/pen/zPrQZp)