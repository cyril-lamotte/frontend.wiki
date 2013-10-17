## Téléchargement & options

* "Github":https://github.com/jackmoore/colorbox
* "Script":https://raw.github.com/jackmoore/colorbox/master/jquery.colorbox-min.js
* "Feuille de style":https://raw.github.com/jackmoore/colorbox/master/example3/colorbox.css
* Options : "www.jacklmoore.com/colorbox":http://www.jacklmoore.com/colorbox

### Joindre le plugin

```html
<script src="assets/js/plugins/jquery.colorbox-min.js"></script>
```


<pre>
<link rel="stylesheet" media="all" href="assets/css/plugins/colorbox.css" />
</pre>

<h3>Mettre en place le déclencheur</h3>
Le lien doit pointer vers le contenu de la popin : #target (inline) ou  target.html (iframe)

<pre>
<a href="#target" class="popin-trigger">Colorbox</a>
<a href="target.html" class="popin-trigger">Colorbox</a>
</pre>

<h3>Mettre en place le popin inline</h3>

bq. Pour les popins "inline" (déjà dans la page) : les insérer dans un conteneur avec _display: none_ pour les laisser invisibles avant le déclenchement du script.

<pre>
<div class="colorbox-wrapper">
	<div id="popin-exemple">
		[HTML]
	</div>
</div><!--/colorbox-wrapper-->
</pre>

<pre>
.colorbox-wrapper { display: none; }
</pre>


<h3>Configuration du plugin</h3>
On gère les popins dans une fonction _managePopins_

<pre><code>$(document).ready(function() {

	// Gérer les popins
	managePopins();

}); // /ready

var managePopins = function () {

	// Éviter les erreurs si le plugin n'est pas joint
	if ( ! $.fn.colorbox )
		return false;

	// Configuration par défaut des popins "inline"
	var cfgPopinInline = {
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

	// Popin "Analyse en cours"
	var popinNomDuPopin = cfgPopinInline;
	popinNomDuPopin .title = 'Titre du popin';
	popinNomDuPopin .href = '#id-du-popin';
	popinNomDuPopin .innerHeight = '180';

	$('.popin-trigger')colorbox( popinNomDuPopin );

}

</code></pre>

<h3>Fermer au clic sur un élément</h3>

<pre>$('.action-close').click(function() {
	$.fn.colorbox.close();
});
</pre>

<h3>Fermer une popin iframe</h3>

<pre><code>$('button.icon-cancel').click(function() {
	window.parent.$.fn.colorbox.close();
});</code></pre>