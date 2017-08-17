> Sources : [Github](https://github.com/jackmoore/colorbox) ( [Script](https://raw.github.com/jackmoore/colorbox/master/jquery.colorbox-min.js) / [Feuille de style](https://raw.github.com/jackmoore/colorbox/master/example3/colorbox.css) )

> Options : www.jacklmoore.com/colorbox

## Installation

```html
<script src="assets/js/plugins/jquery.colorbox-min.js"></script>
```

```html
<link rel="stylesheet" href="assets/css/plugins/colorbox.css" />
```

> Ou intégrer la CSS dans le SASS.

## Markup

Le lien doit pointer vers le contenu de la modale (ancre ou url) :

```html
<a href="#target" class="modal-trigger">Colorbox inline</a>
<a href="target.html" class="modal-trigger">Colorbox iframe</a>
```

### Mettre en place la _modale inline_

> Insérer le/les modales dans un conteneur avec `display: none` pour les laisser invisibles avant le déclenchement du script.

```html
<div class="modals-wrap">
  <div id="modal-example">
    [HTML]
  </div>
</div><!--/modals-wrap-->
```

```css
.modals-wrap { display: none; }
```


## Configuration

```js
/**
 * Defines popins
 */
app.ui.modals = function (options) {

  // Avoid error if colorbox is not defined
  if ( ! $.fn.colorbox )
    return false;


  // Default inline-popin config
  var defaults = {
    trigger: '.popin-trigger',
    inline: true,
    innerWidth: '80%',
    innerHeight: '90%',
    maxWidth: '80%',
    maxHeight: '95%',
    opacity: 0.5,
    overlayClose: true,
    close: '<img src="assets/img/buttons/close.png" alt="Fermer la fenêtre" title="Fermer la fenêtre">',
    fadeOut: 100,
    closeButton: true
  };

  var settings = {};

  // Merge user's options
  settings = $.extend({}, defaults, options);

  $(settings.trigger).colorbox( settings );

};




app.ui.popinsDefault = function() {

  // Close inline
  $('.close-popin').click(function() {
    $.fn.colorbox.close();
  });

  // Close iframe
  $('.close-popin-iframe').click(function() {
    window.parent.$.fn.colorbox.close();
  });


};
```

```js
// Popins
app.ui.popinsDefault();

app.ui.popin({
  trigger: 'a.trigger--login',
  innerWidth: '400',
  innerHeight: 'auto',
});
```



## Redimensionner par rapport au contenu

```js
/* -----------------------------------------------------------------------------
   refreshPopinHeight
----------------------------------------------------------------------------- */

function refreshPopinHeight() {

  // Get popin height
  var popinHeight = $('body').outerHeight();
  var popinMaxHeight = $(parent.window).height() * 0.75;

  // Call parent's colorbox resize function

  parent.$.fn.colorbox.resize({
    innerHeight: Math.min(popinMaxHeight, popinHeight) + "px"
  });
}
```