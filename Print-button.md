```html
<button type="button" class="js-print"><img src="print.png alt="Imprimer" title="Imprimer"></button>
```

```js
// Print
$('button.js-print').click(function (event) {
  window.print();
});
```
