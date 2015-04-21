
// A faire en plugin

```js
/* -----------------------------------------------------------------------------
   Parent height
----------------------------------------------------------------------------- */

$.fn.parentHeight = function() {

  var parentHeight = 0;

  if( $(this).parent().length )
    parentHeight = $(this).parent().get(0).getBoundingClientRect().height;

  $(this).css('minHeight', parentHeight);

  return $(this);

};
```