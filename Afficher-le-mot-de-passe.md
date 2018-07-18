> Transformer temporairement le champ password en champ texte classique afin de dévoiler la saisie.

```js
var $input_pwd = $('#pwd');

// See password.
$('#see-password')
  .on('mousedown', function() {
    $input_pwd.attr('type', 'text');
  })
  .on('touchend', function() {

    if ($input_pwd.hasClass('is-touched')) {
      $input_pwd.attr('type', 'password');
      $input_pwd.removeClass('is-touched');
    }
    else {
      $input_pwd.addClass('is-touched');
    }

  })
  .on('mouseup mouseleave', function() {

    if (!$input_pwd.hasClass('is-touched')) {
      $input_pwd.attr('type', 'password');
    }

  });
```