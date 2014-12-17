## Syntaxe des media-queries

```css
/* Screen width */
@media only screen and (max-width: 767px) {
  /* Mobile styles */
}

/* Screen resolution */
@media (-webkit-min-device-pixel-ratio: 2), (min--moz-device-pixel-ratio: 2), (min-resolution: 2ddpx), (min-resolution: 192dpi) {
  /* HD styles */
}
```

## media-queries avec SASS

* [Mixins media-queries](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/helpers/_layout.scss)

## media-queries avec JavaScript

La fonction `matchmedia` permet d'exécuter un script en fonction des _mediaqueries_.

```js
if( window.matchMedia("(min-width:800px)").matches ) {...}
```

Son support étant encore un peu limité (IE10+) (http://caniuse.com/#feat=matchmedia), on utilise [Modernizr](http://modernizr.com/) pour combler les incompatibilités :

```js
if( Modernizr.mq('only screen and (max-width: 768px)') ) {...}
```

> **Attention :** Penser à gérer les changement de largeur d'écran (Ex: Changement d'orientation).

> Au _domready_, exécuter la fonction (avec détection matchMedia dans la fonction), ensuite, en cas de changement de largeur d'écran, réexécuter la fonction.

> Mettre également des garde-fou pour éviter d'exécuter la fonction 2 fois. (Tester la présence d'une classe par exemple)

```js
$(window).resize(function() {
  activeNavMobile();
}).trigger('resize');
```

