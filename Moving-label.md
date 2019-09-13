Change la position du label au focus du champ ou s'il le champ est complété.

## HTML

```html
<div class="field-wrapper">
  <label class="moving-label">Nom</label>
  <input type="text" [...]>
</div>
```

## CSS

```css
.field-wrapper {
  position: relative;
}

.moving-label {
  position: absolute;
  padding: 0 5px;
  cursor: text;
  line-height: 1.2;
  top: 7px;
  left: 5px;
  transition: all 150ms;
}

.moving-label--focus {
  background: #fff;
  top: -7px;
}
```

## JavaScript

```js
(function($) {

  $.movingLabel = function(element, options) {

    var plugin = this,
        $label = $(element);
    var $input = $label.next();


    // Move focus on load if the field isn't empty.
    if ($input.val()) {
      $label.addClass('moving-label--focus');
    }

    // Focus on input.
    $input.focus(function (event) {
      $label.addClass('moving-label--focus');
    }).blur(function (event) {

      if (!$input.val()) {
        $label.removeClass('moving-label--focus');
      }

    });

  };

  $.fn.movingLabel = function(options) {

    return this.each(function() {

      if (undefined === $(this).data('movingLabel')) {
        var plugin = new $.movingLabel(this, options);
        $(this).data('movingLabel', plugin);
      }

    });

  };

})(jQuery);

```js
// Call.
$('label.moving-label').movingLabel();
```
