## Activer un lien en cliquant sur un div parent.

Insérer la classe `global-link` sur le parent qui deviendra cliquable et `ref-link` sur le lien de référence.

```html
<div class="global-link">
  <a href="#" class="ref-link>Lorem ipsum</a>
</div>
```

```js
/* -----------------------------------------------------------------------------
   Globals links
----------------------------------------------------------------------------- */

var globalLink = function() {

  $('div.global-link').click(function(event) {

    $(this).find('a.ref-link').trigger('click');

  }).find('a.ref-link').click(function(event) {

    event.stopPropagation();
    location.href = $(this).attr('href');

  }).bind('focus blur', function() {
    $(this).parents('div.global-link').toggleClass('global-link-focus');
  });

}
```