<script src="https://gist.github.com/cyril-lamotte/3ec0fc611fc276ccfafb1df210740cac.js"></script>

```html
<input id="field-1" maxlength="4" data-focus-next="field-2" [...]>
<input id="field-2" [...]>
```

```js
$('#field-1').on('keyup', function(event) {
  app.nextFieldAtChar($(this), event);
});
```

```js
/**
  * Go to next field as soon as max-length is reach.
  */
app.nextFieldAtChar = function($field, key) {

  // Get max-length.
  var limit = $field.attr('maxlength');

  // Do not execute control if TAB key is triggered (avoiding keyboard traps).
  if(key == 9 || key == 16)
    return true;

  // Get current input length.
  var length = $field.val().length;

  // Get next field.
  var nextId = $field.attr('data-focus-next');
  var $next = $('#' + nextId);

  // Move focus.
  if($next.length && length >= limit) {
    $next.focus();
  }

  return true;
}
```