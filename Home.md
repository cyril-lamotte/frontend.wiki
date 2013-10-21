## HTML

<div data-height="268" data-theme-id="0" data-slug-hash="DFiaE" data-user="cyril-lamotte" data-default-tab="js" class='codepen'><pre><code>$(document).ready(function() {

	&#x2F;&#x2F; Mettre en évidence les destinations des liens d&#x27;évitement
	skipLinks();

}); &#x2F;&#x2F; &#x2F;ready


&#x2F;&#x2F; Mettre en évidence les destinations des liens d&#x27;évitement
var skipLinks = function() {

  $(&#x27;#skip-links a&#x27;)
		.bind(&#x27;focus blur&#x27;, function() { $( this.hash ).toggleClass( &#x27;target&#x27; ); });
 
}
</code></pre>
<p>See the Pen <a href='http://codepen.io/cyril-lamotte/pen/DFiaE'>%= penName %></a> by Cyril Lamotte (<a href='http://codepen.io/cyril-lamotte'>@cyril-lamotte</a>) on <a href='http://codepen.io'>CodePen</a></p>
</div><script async src="//codepen.io/assets/embed/ei.js"></script>

- Composants
 * [Menu d'accès rapide (Accessibilité)](http://codepen.io/cyril-lamotte/pen/DFiaE)
 * [[Barre d'outils]]
 * [Bloc HTML](http://codepen.io/cyril-lamotte/pen/hAnke)
 * [Bloc media](http://codepen.io/cyril-lamotte/pen/aoCvq)
 * [[Fil d'Ariane]]
 * [Grille HTML](http://codepen.io/cyril-lamotte/pen/Kneaj)
 * [Onglets admin Drupal](http://codepen.io/cyril-lamotte/pen/excld)
 * [Pagination](http://codepen.io/cyril-lamotte/pen/aBrzi)

- Snippets
 * [[Carte de France cliquable par département]]
 * [[favicon]]
 * [[iframe]]
 * Lorem Ipsum : [Texte](http://fr.lipsum.com/feed/html) / [Image placehold.it](http://placehold.it/) ([ex](http://placehold.it/350x150/CCCCCC.png)) / [Image Placekitten](http://placekitten.com/)


### Formulaires
- Composants d'interface
 * [Zone de texte](http://codepen.io/cyril-lamotte/pen/ezuIL)
 * [Zone de texte multiligne](http://codepen.io/cyril-lamotte/pen/ErpKf)
 * [Liste déroulante](http://codepen.io/cyril-lamotte/pen/jgxFA)
 * [Case à cocher / Radio](http://codepen.io/cyril-lamotte/pen/rdusF)
 * [Sélection de fichier](http://codepen.io/cyril-lamotte/pen/lIyck)
 * [Sélection de date](http://codepen.io/cyril-lamotte/pen/Dfgyo)
 * [Boutons de validation](http://codepen.io/cyril-lamotte/pen/gLElo)
- [Formulaire base](http://codepen.io/cyril-lamotte/pen/iJdKk)
- Formulaires complets
 * [Formulaire de connexion](http://codepen.io/cyril-lamotte/pen/vrBpz)
 * [Formulaire de recherche](http://codepen.io/cyril-lamotte/pen/qtsfp)
- Snippets
 * [Supprimer l’espace intérieur des buttons ou input dans Firefox](http://codepen.io/cyril-lamotte/pen/LtjJI)

***

## CSS
- CSS3
 * Specs W3C [Animations](http://www.w3.org/TR/css3-animations/), [Transforms](http://www.w3.org/TR/css3-transforms/)
 * [Support de HTML5 & CSS3](http://fmbip.com/litmus)
 * Syntaxe des effets CSS3 : [css3please](http://css3please.com/)
 * [Éditeur de dégradé CSS3](http://www.colorzilla.com/gradient-editor/)
 * Compatibilité avec Internet Explorer
    * [CSS3pie](http://css3pie.com/)
    * [RGBa](http://kimili.com/journal/rgba-hsla-css-generator-for-internet-explorer)
- [Bootstrap](http://getbootstrap.com)
 * [Datepicker pour Bootstrap](http://www.malot.fr/bootstrap-datetimepicker/index.php)
* [[Media queries & Responsive design]]
* [[Polices]]
* [[SASS]]
* [Micro clearfix](http://nicolasgallagher.com/micro-clearfix-hack/)
* Snippets
 * [Comment centrer verticalement sur tous les navigateurs ?](http://www.alsacreations.com/tuto/lire/1032-comment-centrer-verticalement-sur-tous-les-navigateurs.html (Alsacréations))
 * [[Curseur personnalisé]]
 * [Émuler position: fixed avec IE6](https://gist.github.com/cyril-lamotte/5444366)
 * [Flexbox](http://codepen.io/cyril-lamotte/pen/lnqfe)
 * [normalize.css](https://github.com/necolas/normalize.css)
 * [IE10 : Masquer le 'clear-button'](http://msdn.microsoft.com/en-us/library/windows/apps/hh465740.aspx)

***

## Scripts

- Bibliothèques
 * [jQuery](http://jquery.com)
 * [jQuery UI](http://jqueryui.com)
 * [Modernir](http://modernizr.com/docs/)

- Plugins
 * [scrollTo](https://github.com/flesler/jquery.scrollTo)
 * [Gestion du clavier](https://github.com/marquete/kibo)
 * [Autocomplétion avec jQuery UI](https://gist.github.com/cyril-lamotte/5480296)
 * [[Infobulles personnalisées]]
 * [[Composants de formulaire personnalisés]]
 * [Hammer.js - Gérer les 'gestes'](http://eightmedia.github.io/hammer.js/)
 * [[Preloader]]
 * [[Carousel]]
 * [[Position()]]
 * Popins, modales : [[Popin Colorbox]], [Fancybox](http://fancyapps.com/fancybox/)
 * [[Plugin jQuery : Collapse]]
 * [[Plugin jQuery : Datepicker]]
 * [Trunk.js Menu responsive](http://www.roblukedesign.com/trunk/trunk.html)

- Polyfills
 * [[Placeholder]]
 * [Modernizr html5 cross-browsers polyfills](https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-browser-Polyfills)
 * [IE expand select width](http://powerkiki.github.io/ie_expand_select_width/)

- Snippets
 * [Caractères spéciaux en octal](http://www.pjb.com.au/comp/diacritics.html)
 * [[Récupérer l'ancre dans l'URL]]
 * [[Tester l'existence d'une fonction]]

***

## Workflow

- Qualité
 * [[Guide de développement frontend]]
 * [[Guide CSS]]
 * [[Guide accessibilité]]
 * [[Contrôle de qualité HTML]]
 * [[Compatibilité navigateurs]]

- Graphisme
 * [[Styles des composants d'interface (formulaire)]]
 * [[Style des boutons "parcourir"]]
 * [[Polices]]

- Logiciels
 * [[Logiciels]]
 * [[Sublime Text]]

- Documentation
 * [[Inspecter-sur-iOS-(iPhone,-iPad-ou-le-simulateur)-avec-Safari]]
 * [[Éditer le fichier hosts sous Mac]]
 * [[Modifier l'UUID d'une MV VirtualBox]]
 * [Google et microdonnées](https://support.google.com/webmasters/answer/99170?hl=fr)
 * [Schémas de microdonnées](http://schema.org/docs/full.html)
 * [Support du HTML et CSS dans les clients email courants](http://www.campaignmonitor.com/css/)