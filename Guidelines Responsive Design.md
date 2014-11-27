## A placer dans le `<head>` HTML

```html
<meta name="viewport" content="initial-scale=1.0">
<meta name="format-detection" content="telephone=no">
```

> [Voir l'exemple](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/layout.html)

## Breakpoints

Ci-dessous les _points de ruptures_ principaux. Si nécessaires, des points de ruptures intermédiaires peuvent être ajoutés.

Taille d'écrans                 | Largeurs en px
--------------------------------|---------------
Très petits écrans / Smartphone | < 768px
Petits écrans / Tablettes       | ≥ 768px
Écrans moyens / Bureaux         | ≥ 992px
Écrans larges / Bureaux         | ≥ 1200px

> Les données sont basées sur la référence de bootstrap (http://getbootstrap.com/css/#responsive-utilities)

* Voir la syntaxe des [[media-queries]]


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
## Internet explorer ≤ 8

Le RWD est compatible à partir d'IE9 (http://caniuse.com/#feat=css-mediaqueries).
Pour les anciennes version d'IE, mettre un `min-width` sur le _wrapper_ du site pour éviter le redimensionnement. Inutile de surcharger les utilisateurs d'anciennes version avec des scripts comme Respond.js, il n'y a pas de tablette/smartphone sous IE8.

## Mediaqueries avec JavaScript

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



## Bonnes pratiques

* Pour du mobile, étirer les images de contenu à 100%.

## Mauvaises pratiques

* Ne pas utliser `word-break: break-all;` qui coupe les mots au milieu (incorrect en Français).

## Outils de test de résolution / pixel ratio

- [mqtest.io](http://mqtest.io)