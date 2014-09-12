## Sources & options

* Bower ```bower install colorbox```
* [Github](https://github.com/jackmoore/colorbox) ( [Script](https://raw.github.com/jackmoore/colorbox/master/jquery.colorbox-min.js) / [Feuille de style](https://raw.github.com/jackmoore/colorbox/master/example3/colorbox.css) )
* Options : www.jacklmoore.com/colorbox


### Joindre le plugin

```html
<script src="assets/js/plugins/jquery.colorbox-min.js"></script>
```

```html
<link rel="stylesheet" media="all" href="assets/css/plugins/colorbox.css" />
```

### Mettre en place le déclencheur
Le lien doit pointer vers le contenu de la popin : #target (inline) ou  target.html (iframe)

```html
<a href="#target" class="popin-trigger">Colorbox</a>
<a href="target.html" class="popin-trigger">Colorbox</a>
```

### Mettre en place le popin inline

> Pour les popins "inline" (déjà dans la page) : les insérer dans un conteneur avec _display: none_ pour les laisser invisibles avant le déclenchement du script.

```html
<div class="popins-wrapper">
	<div id="popin-exemple">
		[HTML]
	</div>
</div><!--/popins-wrapper-->
```

```css
.popins-wrapper { display: none; }
```


### Configuration du plugin
On gère les popins dans une fonction _managePopins_

```js
$(document).ready(function() {

	// Popins settings
	managePopins();

}); // /ready

/* -----------------------------------------------------------------------------
   Manage popins
----------------------------------------------------------------------------- */

var managePopins = function () {

  // Avoid error if colorbox is not defined
  if ( ! $.fn.colorbox )
    return false;

  // Default inline-popin config
  var cfgPopinDefault = {
    iframe: true,
    innerWidth: '60%',
    innerHeight: '80%',
    opacity: 0.8,
    overlayClose: true,
    close: 'Fermer',
    fadeOut: 100,
    closeButton: false
  }


  $('.popin-trigger').colorbox( cfgPopinDefault );

  // Popin X
  //var popinX = $.extend({}, cfgPopinDefault);
  //popinXXX.title = 'Titre du popin';
  //popinXXX.innerHeight = '180';
  //$('.popin-trigger-xxxx').colorbox( popinNomDuPopin );


  // Close inline
  $('.close-popin').click(function() {
    $.fn.colorbox.close();
  });

  // Close iframe
  $('.close-popin-iframe').click(function() {
    window.parent.$.fn.colorbox.close();
  });

}
```