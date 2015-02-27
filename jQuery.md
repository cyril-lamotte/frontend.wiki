## Récupérer la version courante de jQuery

```js
// Get jQuery current version
$.fn.jquery
```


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