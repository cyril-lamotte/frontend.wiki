> [CanIUse : Flexbox](http://caniuse.com/flexbox)

## HTML

```html
<div class="flexbox-wrapper">
  <div data-flexbox-pos-xs="3">1</div>
  <div data-flexbox-pos-xs="4">2</div>
  <div data-flexbox-pos-xs="1">3</div>
  <div data-flexbox-pos-xs="2">4</div>
</div><!--/flexbox-wrapper-->
```

## Mixins

```scss
@mixin flex-col {

  // Flexbox 3 versions
  // > http://caniuse.com/#feat=flexbox
  // > Not working on IE9 (but no mobile device on IE9 right ?)

  // Version 1 : Firefox <= 21, Safari <= 6, Safari iOS <= 6.1, Android Browser <= 4.3
  @include flexbox((
    display: box,
    box-orient: vertical
  ), $version: 1);


  // Version 2 : IE10
  @include flexbox((
    display: flexbox,
    flex-direction: column
  ), $version: 2);


  // Version 3 : IE11, Chrome, FF, Safari 6.1, Safari iOS 7.1, Android Browser 4.4
  @include flexbox((
    display: flex,
    flex-direction: column
  ));

}
```
## CSS

```css
/* -----------------------------------------------------------------------------
   Flexbox
----------------------------------------------------------------------------- */

/* Demo */
.fb {
  font-weight: bold;
  text-align: center;
  padding: 0.5em;
}
div[data-flexbox-pos-xs="1"] { background: papayawhip; }
div[data-flexbox-pos-xs="2"] { background: lightyellow; }
div[data-flexbox-pos-xs="3"] { background: #efefef; }
div[data-flexbox-pos-xs="4"] { background: palegoldenrod; }


@media (max-width: 767px) {

  .flexbox-wrapper {
    display: -webkit-box; /* Initiate flexbox */
    display: -moz-box;
    display: -ms-flexbox;
    display: -webkit-flex;
    display: flex;
    -moz-box-orient:vertical; /* Establishes the direction of reordering - we want the y-axis */
    -webkit-box-orient:vertical;
    -ms-box-orient: vertical;
    -webkit-flex-direction: column;
    flex-direction: column;
  }



  div[data-flexbox-pos-xs="1"] {
    -moz-box-ordinal-group: 1;
    -webkit-box-ordinal-group: 1;
    -ms-flex-order: 1;
    -webkit-order: 1;
    order: 1;
  }

  div[data-flexbox-pos-xs="2"] {
    -moz-box-ordinal-group: 2;
    -webkit-box-ordinal-group: 2;
    -ms-flex-order: 2;
    -webkit-order: 2;
    order: 2;
  }

  div[data-flexbox-pos-xs="3"] {
    -moz-box-ordinal-group: 3;
    -webkit-box-ordinal-group: 3;
    -ms-flex-order: 3;
    -webkit-order: 3;
    order: 3;
  }

  div[data-flexbox-pos-xs="4"] {
    -moz-box-ordinal-group: 4;
    -webkit-box-ordinal-group: 4;
    -ms-flex-order: 4;
    -webkit-order: 4;
    order: 4;
  }


}
```