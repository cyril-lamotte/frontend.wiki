

```js
var context = '.results__list';

// Select all
$('#select-all', context).click(function (event) {


  if( $(this).is(':checked') )
    $('input:not(:checked)', context).prop('checked', true);
  else {
    $('input:checked', context).prop('checked', false);
  }

});
```