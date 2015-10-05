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
<div class="popins-wrapper">
  <div id="popin-exemple">
    [HTML]
  </div>
</div><!--/popins-wrapper-->
```

```css
.popins-wrapper { display: none; }
```


## Configuration

[Gestion de popins](https://github.com/cyril-lamotte/frontend/blob/master/modules/colorbox/popins.js)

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