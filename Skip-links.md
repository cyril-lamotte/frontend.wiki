## Usage

### Objectif

Ils permettent d'accéder rapidement à une zone de contenu et évitent potentiellement un grand nombre de tabulations (les menus en général). Les utilisateurs ne pouvant pas utiliser de souris bénéficient de cette technique.

### Sont-ils obligatoires ?

Leur présence est obligatoire, cependant, ils peuvent ne pas être affichés par défaut, l'essentiel étant qu'il apparaissent au moment de la première tabulation. Toutefois, il est préférable de les laisser affichés car ils peuvent être utiles aux malvoyants.

### Bonne pratique

A la tabulation sur les liens d'évitement, mettre en évidence la zone de destination

### Exemples

* Liens texte : "economie.gouv.fr":http://www.economie.gouv.fr
* Apparition à la tabulation : "BBC.co.uk":http://www.bbc.co.uk, "alsacreations.com":http://www.alsacreations.com
* Mise en avant des zones : "eafra.eu":http://eafra.eu
* [Tester les liens d'évitement](http://cyril-lamotte.github.io/framework/components/skip-links/)


## HTML

```html
<!--Quick access menu-->
<nav id="skip-links" role="navigation">
	<ul>
		<li><a href="#a_nav">Aller au menu</a></li>
		<li><a href="#a_content">Aller au contenu principal</a></li>
		<li><a href="#a_search">Aller à la recherche</a></li>
	</ul>
</nav>
```

## SASS

Voir [_skip-links.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/ui/_skip-links.scss)

## CSS

```css
/* -----------------------------------------------------------------------------
   Skip links
----------------------------------------------------------------------------- */

#skip-links { margin: 0; padding: 0; position: absolute; top: 0;  left: 0; }
#skip-links li { display: inline; background: none; padding: 0; margin-right: 0.5em; }
#skip-links a:link,
#skip-links a:visited {
	position: absolute; top: 0; left: -9999em;
	background-color: #fff;
	padding: 0.5em;
}

#skip-links a:focus,
#skip-links a:active {
	left: 0;
}

.target { outline: 2px dashed red; overflow: hidden; }
```

## JavaScript

```js
/* -----------------------------------------------------------------------------
   Skip-links
----------------------------------------------------------------------------- */

var skipLinks = function() {

  $('#skip-links a').bind('focus blur', function() {

    $( this.hash )
      .toggleClass('target')
      .attr('tabindex', '-1');
    });

}


/* Execute code when the DOM is fully loaded */
$(document).ready(function() {

  // Skip-links
  skipLinks();

});
```