Utiliser cette technique pour laisser un contenu accessible aux lecteurs d'écran mais invisible à l'écran (Exemple: Label masqué).

> Yahoo! method : https://developer.yahoo.com/blogs/ydn/clip-hidden-content-better-accessibility-53456.html

```scss
// Hide element except for screen-readers.
//
// @link https://developer.yahoo.com/blogs/ydn/clip-hidden-content-better-accessibility-53456.html Yahoo! method
//
// span {
//   @include hide-text;
// }
@mixin hide-text {
  position: absolute !important;
  clip: rect(1px, 1px, 1px, 1px);
  padding: 0 !important;
  border: 0 !important;
  height: 1px !important;
  width: 1px !important;
  overflow: hidden;
}
```

```html
<label for="id" class="visually-hidden">Label</label>
```
