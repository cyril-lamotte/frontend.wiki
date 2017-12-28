## Supprimer la flèche par défaut

```css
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