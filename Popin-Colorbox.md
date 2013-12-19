## Sources & options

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

	// Gérer les popins
	managePopins();

}); // /ready


/* -----------------------------------------------------------------------------
   Gérer les popins
----------------------------------------------------------------------------- */
var managePopins = function () {

	// Éviter les erreurs si le plugin n'est pas joint
	if ( ! $.fn.colorbox )
		return false;

	// Configuration par défaut des popins "inline"
	var cfgPopinDefault = {
			inline: true,
			innerWidth: '570',
			innerHeight: '60%',
			opacity: 0.8,
			overlayClose: false,
			close: 'Fermer',
			fadeOut: 100
	}


	// Configuration spécifiques
	// -------------------------

	// Popin X
	var popinNomDuPopin = $.extend({}, cfgPopinDefault);
	popinNomDuPopin.title = 'Titre du popin';
	popinNomDuPopin.href = '#id-du-popin';
	popinNomDuPopin.innerHeight = '180';

	$('.popin-trigger').colorbox( popinNomDuPopin );

}
```

### Fermer au clic sur un élément

```js
$('button').click(function() {
	$.fn.colorbox.close();
});
```

### Fermer une popin iframe

```js
$('button').click(function() {
	window.parent.$.fn.colorbox.close();
});
```