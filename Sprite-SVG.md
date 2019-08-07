
## CSS

```scss
.icon {
  width: 1em;
  fill: currentColor;
  vertical-align: -0.15em; // Alignement with text.
  overflow: hidden; // FIX IE : Hide overflow.
}

// Custom styles.
.icon--map-marker {
  width: 32px;
  fill: gold;
  stroke: coral;
  stroke-width: 5%;
  stroke-linejoin: round;
}
```

## HTML

```html
<svg class="icon icon--map-marker" viewBox="0 0 16 21">
  <use xlink:href="assets/img/svg-sprites.svg#map-marker" />
</svg>
```

## Masquer pour les lecteur d'écran

```html
<svg [..] aria-hidden="true>
```