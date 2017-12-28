## Supprimer la flèche par défaut

```scss
summary {
  display: block;

  &:before {
    display: none;
  }

  &::-webkit-details-marker {
    display: none;
  }
}
```