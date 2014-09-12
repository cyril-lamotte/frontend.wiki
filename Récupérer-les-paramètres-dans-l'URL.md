```js
/* -----------------------------------------------------------------------------
   Get URL params
----------------------------------------------------------------------------- */

function getParams() {

  var url = window.location.href.split('?')[1];
  if( !url)
    return false;

  var params = url.split('&');

  var output_params = [];

  $.each(params, function(k, v) {

    var p = v.split('=');

    var obj = {};
    obj[p[0]] = p[1];
    output_params.push(obj);

  });

  return output_params;
};
```
