## Installation

> Sources : [Github](https://github.com/jackmoore/colorbox) ( [Script](https://raw.github.com/jackmoore/colorbox/master/jquery.colorbox-min.js) / [Feuille de style](https://raw.github.com/jackmoore/colorbox/master/example3/colorbox.css) )



```html
<script src="assets/js/plugins/jquery.colorbox-min.js"></script>
```

```html
<link rel="stylesheet" href="assets/css/plugins/colorbox.css" />
```

## Markup

Le lien doit pointer vers le contenu de la popin :

```html
<a href="#target" class="popin-trigger">Colorbox inline</a>
<a href="target.html" class="popin-trigger">Colorbox iframe</a>
```

### Mettre en place le _popin inline_

> Insérer le/les popins dans un conteneur avec `display: none` pour les laisser invisibles avant le déclenchement du script.

```html
<div class="popins-wrap">
  <div id="popin-exemple">
    [HTML]
  </div>
</div><!--/popins-wrap-->
```

```css
.popins-wrap { display: none; }
```


## Configuration

```js
/**
 * Defines popins
 */
app.ui.popin = function (options) {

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

  $('#a_search').popPanel({
    closeTrigger: 'button.pop-panel--close-trigger',
    autoFocus: false,
    position: {
      my: 'left top',
      at: 'left bottom+10',
      collision : 'flip'
    }
  });
```


> Options : www.jacklmoore.com/colorbox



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