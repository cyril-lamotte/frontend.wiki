## Ascenseur

Les tableaux larges dépassent des écrans mobiles, on ajoute un ascenseur horizontal :

```css
.table-wrap {
  overflow: auto;
}
```

```js
$('table').wrap('<div class="table-wrap"></div>');
```


## Passage sur 1 colonne

```css
table,
table tr,
table tbody,
table tr,
table td {
  display: block;
}
```