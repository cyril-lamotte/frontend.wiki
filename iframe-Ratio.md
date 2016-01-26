Conserver le ratio d'une `iframe` ou d'un `object` en responsive design.

## SASS

```scss
/// Maintain ratio of iframes / objects...
///
/// @param {Int} $ratio [9/16] - Ratio 16/9
/// @group layout
///
/// @example scss
/// .foo {
///   @include ratio-wrap(3/4);
/// }
@mixin ratio-wrap($ratio: 9/16) {
  position: relative;
  padding-bottom: $ratio * 100%;
  height: 0;

  object,
  iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
  }
}
```

## JavaScript

```js
/**
 * Maintain ratio of iframes / objects...
 * Create wrapper arround iframe
 *
 * @link https://css-tricks.com/NetMag/FluidWidthVideo/Article-FluidWidthVideo.php
 */
app.ui.ratioWrap = function($el) {

  // Calculate ratio
  $el.attr('data-aspect-ratio', ($el.height() / $el.width()).toFixed(4)  );

  // Wrap the object
  $el.wrap('<div class="ratio-wrap"></div>');

  // Remove hard coded dimensions
  $el
    .removeAttr('width')
    .removeAttr('height');

};
```

```js
app.ui.ratioWrap( $('.field-content iframe') );
```