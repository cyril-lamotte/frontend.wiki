
> Transformer temporairement le champ password en champ texte classique afin de dévoiler la saisie.

:thumbsup: [Bonne pratique opquast](https://checklists.opquast.com/fr/oqs-v3/criteria/les-caracteres-saisis-dans-un-champ-de-mot-de-passe-peuvent-etre-affiches-en-clair)

https://checklists.opquast.com/fr/oqs-v3/criteria/les-caracteres-saisis-dans-un-champ-de-mot-de-passe-peuvent-etre-affiches-en-clair

```html
<button type="button" id="see-password" class="see-password" title="Voir le mot de passe"><span>Voir le mot de passe</span></button>
```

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