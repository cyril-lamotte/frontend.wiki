## Principe

Les liens d'évitement sont affichés à la première pression de la touche `tab`.

> Les utilisateurs ne pouvant pas utiliser de souris bénéficient de cette technique.

> [Tester les liens d'évitement](http://cyril-lamotte.github.io/framework/components/skip-links/)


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