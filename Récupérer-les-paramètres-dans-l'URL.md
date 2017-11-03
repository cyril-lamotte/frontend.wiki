```js
/**
 * Get URL params.
 */
app.getParams = function() {

  var url = window.location.href.split('?')[1];
  if (!url)
    return false;

  var params = url.split('&');

  var output_params = [];

  $.each(params, function(k, v) {

    var p = v.split('=');
    var obj = {};

    if (p[1].indexOf('#') != -1) {
      obj[p[0]] = p[1].substring(0, p[1].indexOf('#'));
    }
    else {
      obj[p[0]] = p[1];
    }
    output_params.push(obj);
  });

  return output_params;

};
```
