## Version de jQuery

```js
// Get jQuery current version
jQuery.fn.jquery
```

## Evènement `live`

```js
$(document).on('click', '.my-button', function() {
  // Code
});
```

> Attention si un `stopPropagation()` est présent, ça ne fonctionnera pas. (Possibilité d'utiliser un autre évènement comme `mouseup`)

## "Check all" checkbox

```js
// Select all
$('#select-all').click(function (event) {

  if( $(this).is(':checked') )
    $('input:not(:checked)').prop('checked', true);
  else
    $('input:checked').prop('checked', false);

});
```