
## media-queries avec SASS

```scss
// -----------------------------------------------------------------------------
// Media Queries
// -----------------------------------------------------------------------------

// Until
@mixin mq-until($width, $orientation: 'landscape') {

  // Add orientation statement for targeting landscape devices
  @if $width == $breakpoint-md {

    @media only screen and (max-device-width: 1024px) and (orientation : $orientation), only screen and (max-width: $width - 1) {
      @content;
    }

  } @else if $width == $breakpoint-sm {

    @media only screen and (max-device-width: 767px) and (orientation : $orientation), only screen and (max-width: $width - 1) {
      @content;
    }

  } @else {

    @media only screen and (max-width: $width - 1) {
     @content;
    }

  }

}
```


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
});

activeNavMobile();
```

