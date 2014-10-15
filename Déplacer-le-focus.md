Déplacer le focus aprés atteinte de la limite de saisie `maxlength`.

```js
/* -----------------------------------------------------------------------------
   Déplacer automatiquement le focus aprés la saisie
----------------------------------------------------------------------------- */

var moveFocusAfter = function() {

  $('input.move-focus-after').on('keyup', function(event) {

    var field = $(this);
    var triggerLength = field.attr('maxlength');
    var length = field.val().length;
    var key = event.which;

    // Ignorer les touches TAB, shift, ctrl, flèches
    if(key == 9 || key == 16 || key == 17 || key == 18 || key == 37 || key == 38 || key == 39 || key == 40)
      return true;

    // Répérer le champ suivant
    var nextField = field.nextAll('input').eq(0);

    // Une fois la limite atteinte, déplacer le focus
    if(nextField.length && length >= triggerLength)
      nextField.focus();

  });

}
```