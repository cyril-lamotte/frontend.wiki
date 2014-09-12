> Utilisation de `:after`

> Compatibilité : IE8+

```scss
.section-title {
  position: relative;
  padding: 0 0 10px;

  &:after {
    content: '';
    display: block;
    position: absolute;
    bottom: 0;
    left: 0;
    width: 60px;
    height: 3px;
    background-color: $brand;
  }
}
```