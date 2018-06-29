```html
<button type="button" data-init="print" title="Imprimer"><span>Imprimer</span></button>
```

```js
// Print.
$('button[data-init="print"]').click(function (event) {
  window.print();
});
```
