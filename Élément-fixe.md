## Plugin

```js
/* -----------------------------------------------------------------------------
   Fixed element
----------------------------------------------------------------------------- */

$.fn.fixedElement = function (options) {

  var $fixed = $(this);
  if (!$fixed.length) return;
  var fixedOffset = $fixed.offset().top;

  $(window).scroll(function () {

    var scrollTop = $(window).scrollTop();

    if ( scrollTop > fixedOffset + options.yOffset ) {
     $fixed.addClass('fixed-element');
    }
    else {
      $fixed.removeClass('fixed-element');
    }

  });

};
```

## Appel du plugin

```js
$(document).ready(function() {
  $('.exemple').fixedElement({
    yOffset: -39
  });
});
```


## CSS

```css
.fixed-element {
  position: fixed;
  top: 0;
}
```

> Note : Sans définir de `left` ou `right`, l'élément sera position en par rapport à son parent.
