## Convention d'écriture

* Les fichiers de script devront limiter la portée de leurs variables en utilisant un _module pattern_, nous utilisons les "[bonnes pratiques recommandées par Drupal](http://drupal.org/node/756722#using-jquery)"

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

* Les éléments non-fonctionnel quand JavaScript est désactivé ne doivent pas être
affichés (Ex : Bouton de défilement « Suivant » / « Précédent » d’une galerie photo).
* Chaque script est utilisable au clavier et à la souris
* Chaque script générant un mouvement peut être stoppé et relancé.