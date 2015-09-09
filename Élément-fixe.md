## Plugin

```js
/**
 * Targeted element will be fixed while scrolling
 * @param {object} options
 * @param {object} options.yOffset - Vertical offset
 * @param {object} options.follow - jQuery Object to follow
 */
$.fn.fixedElement = function (options) {

  var $fixed = $(this);
  if (!$fixed.length) return;
  var fixedOffset = $fixed.offset().top;
  var followOffset = 0;
  var fixedOffsetBottom = 0;

  $(window).scroll(function () {

    var scrollTop = $(window).scrollTop();

    if ( scrollTop > fixedOffset + options.yOffset ) {
     $fixed.addClass('fixed-element');
    }
    else {
      $fixed.removeClass('fixed-element');
    }


    // Fixed offset limit
    if( options.follow ) {

      followOffset = options.follow.offset().top + options.follow[0].getBoundingClientRect().height;
      fixedOffsetBottom = fixedOffset + $fixed[0].getBoundingClientRect().height;

      if( fixedOffsetBottom > followOffset )
      {
        $fixed.removeClass('fixed-element');
      }

    }

  });

};
```

## Appel du plugin

```js
$(document).ready(function() {

  $('.exemple').fixedElement({
    yOffset: 0,
    follow: $('.content')
  });

});
```


## CSS

```css
.fixed-element {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
}
```

> Note : Sans définir de `left` ou `right`, l'élément sera position en par rapport à son parent.
