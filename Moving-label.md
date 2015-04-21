## CSS

```css
.form-row {
  position: relative;
}

.moving-label {
  position: absolute;
  padding: 0 5px;
  cursor: text;
  line-height: 1.2;
  top: 7px;
  left: 5px;
  @include transition(all 300ms);
}

.moving-label-focus {
  background: #fff;
  top: -7px;
}
```

## JavaScript

```js
/* -----------------------------------------------------------------------------
   Moving label   
----------------------------------------------------------------------------- */

$.fn.movingLabel = function() {

  $(this).each(function(i, el) {

    var $label = $(this);
    var $input = $label.next();

    // Move focus on load if the field isn't empty
    if( $input.val() ) {
      $label.addClass('moving-label-focus');
    }

    // Focus on input
    $input.focus(function (event) {
      $label.addClass('moving-label-focus');
    }).blur(function (event) {

      if( ! $input.val() ) {
        $label.removeClass('moving-label-focus');
      }

    });

  });

  return $(this);

};
```

```js
$(document).ready(function() {
  $('label.moving-label').movingLabel();
});
```