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


    // Fixed offset limit
    offsetLimit = options.hideOnSameScroll.offset().top + options.hideOnSameScroll[0].getBoundingClientRect().height;
    fixedOffsetBottom = $fixed.offset().top + $fixed[0].getBoundingClientRect().height;

    if( fixedOffsetBottom > offsetLimit )
    {
      $fixed.removeClass('fixed-element');
    }


  });

};
```

## Appel du plugin

```js
$(document).ready(function() {
  $('.exemple').fixedElement({
    yOffset: 0,
   hideOnSameScroll: $('.content')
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
