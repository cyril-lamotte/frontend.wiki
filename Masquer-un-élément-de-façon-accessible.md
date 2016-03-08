Utiliser cette technique pour laisser un contenu accessible aux lecteurs d'écran mais invisible à l'écran (Exemple: Label masqué).

> Yahoo! method : https://developer.yahoo.com/blogs/ydn/clip-hidden-content-better-accessibility-53456.html

```scss
/// Hidden except for screen-readers
///
/// @group utils
/// @link https://developer.yahoo.com/blogs/ydn/clip-hidden-content-better-accessibility-53456.html Yahoo! method
///
/// @example scss - Usage
/// .foo {
///   @include hide-text;
/// }
@mixin hide-text {
  position: absolute !important;
  clip: rect(1px 1px 1px 1px); // IE6, IE7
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
