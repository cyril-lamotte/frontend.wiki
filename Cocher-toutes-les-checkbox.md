// A faire en plugin

```js
/* -----------------------------------------------------------------------------
   Select All
----------------------------------------------------------------------------- */

var selectAll = function() {

  $('#select-all').click(function (event) {

    var $wrapperAll = $(this).parents('table');

    if( $(this).is(':checked') ) {

      // Check all
      $wrapperAll.find('input:not(:checked)').trigger('click');

    }
    else {

      // Uncheck all
      $wrapperAll.find('input:checked').trigger('click');

    }

  });

};
```