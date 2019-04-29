> Sources : [Github](https://github.com/jackmoore/colorbox) ( [Script](https://raw.github.com/jackmoore/colorbox/master/jquery.colorbox-min.js) / [Feuille de style](https://raw.github.com/jackmoore/colorbox/master/example3/colorbox.css) )

> [Clean CSS 1.6.4](https://codepen.io/cyril-lamotte/pen/xeerVw)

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
<a href="#target" data-init="colorbox">Colorbox inline</a>
<a href="target.html" data-init="colorbox" data-modal-type="small">Colorbox iframe</a>
```

> Les attributs `data-init` permettent le déclenchement, et `data-modal-type` permet de préciser des options.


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
  * Enable modals.
  */
app.modals = function() {

  var colorboxDefault = {
    inline: true,
    innerWidth: '80%',
    innerHeight: '90%',
    maxWidth: '80%',
    maxHeight: '95%',
    opacity: 0,
    overlayClose: true,
    fadeOut: 100,
    closeButton: true,
    close: '<img src="assets/img/buttons/close.png" alt="Fermer la fenêtre" title="Fermer la fenêtre">',
    onOpen: function() {
      $('body').addClass('modal-is-open');
    },
    onClosed: function() {
      $('body').removeClass('modal-is-open');
    }
  };

  var $triggers = $('a[data-init="colorbox"]');

  // Custom settings.
  $triggers.each(function(i, el) {

    var colorboxSettings = colorboxDefault;
    var modalType = $(this).attr('data-modal-type');

    if (modalType == 'small') {
      colorboxSettings.innerWidth = '480';
      colorboxSettings.innerHeight = '400';
    }

    $(this).colorbox(colorboxSettings);
  });

  // Close inline.
  $('.close-popin').click(function() {
    $.fn.colorbox.close();
  });

  // Close iframe.
  $('.close-popin-iframe').click(function() {
    window.parent.$.fn.colorbox.close();
  });

};
```


## Redimensionner la fenêtre par rapport au contenu

```js
/**
  * Resize modal.
  */
function refreshModalHeight() {

  // Get modal height
  var modalHeight = $('body').outerHeight();
  var modalMaxHeight = $(parent.window).height() * 0.75;

  // Call parent's colorbox resize function
  parent.$.fn.colorbox.resize({
    innerHeight: Math.min(modalMaxHeight, modalHeight) + "px"
  });
}
```