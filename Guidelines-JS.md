## Convention d'écriture

* Les scripts devront limiter la portée de leurs variables en utilisant un _module pattern_, nous utilisons les "[bonnes pratiques recommandées par Drupal](http://drupal.org/node/756722#using-jquery)"

```js
(function ($) {

/* Execute code when the DOM is fully loaded */
$(document).ready(function() {
  // Code
});

// Code
})(jQuery);
```


* Les variables contenant un objet jQuery sont préfixées par `$`.

```js
var $foo = $('.bar');
```

### Documentation

Les fonctions sont commentées avec les conventions JSdoc - http://usejsdoc.org/

```js
/**
 * Targeted element will be fixed while scrolling
 * @param {object} options
 * @param {object} options.yOffset - Vertical offset
 * @param {object} options.follow - jQuery Object to follow
 */
$.fn.function = function (options) {
...
}
```

## Bibliothèques

* [jQuery](http://jquery.com) pour ajouter des comportements sur les pages. (Si possible tout de même, utiliser du [Vanilla JS](http://vanilla-js.com/).)
* [Modernizr](http://modernizr.com/) pour détecter les capacités des navigateurs.

## Qualité & performances

Avec jQuery, utiliser des sélecteurs les plus spécifique possibles pour gagner en performance. ([Optimiser les sélecteurs jQuery](http://learn.jquery.com/performance/optimize-selectors/))

```js
$('.bar'); // Correct mais lent
$('div.bar'); // Plus rapide
```

## Accessibilité

* Chaque script est utilisable au clavier et à la souris
* Chaque script générant un mouvement peut être stoppé et relancé.


## Performances

* [Éviter de lancer un layout](http://gent.ilcore.com/2011/03/how-not-to-trigger-layout-in-webkit.html)
* [Polyfill requestAnimationFrame](https://gist.github.com/paulirish/1579671)


