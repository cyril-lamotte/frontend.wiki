
* [Demo sur Codepen](https://codepen.io/cyril-lamotte/pen/YLVOox)

```scss
.grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(100px, 1fr));
  grid-auto-rows: 100px;
  grid-auto-flow: dense;
  grid-gap: 10px;
}

.item-1x2 {
  grid-row: span 2;
}

.item-2x2 {
  background-color: red;
  grid-column: span 2;
  grid-row: span 2;
}
```