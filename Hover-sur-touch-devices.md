> Fonctionne sur iOS et Android

```js
// Touch devices : Show hover on tap.
var $cards = $('.hover-tap');
$cards.on('touchend', function (event) {

  var $link = $(this);

  if ($link.hasClass('hover')) {
    return true;
  } else {
    $link.addClass('hover');
    $cards.filter('.hover').not(this).removeClass('hover');
    return false;
  }

});
```