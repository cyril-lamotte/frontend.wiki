## Performances avec JavaScript et `throttle`

> Pour lancer des animations au `resize` ou au `scroll`, utiliser "[throttle](https://github.com/cowboy/jquery-throttle-debounce)" qui permet de ne déclencher une fonction qu'une seule fois dans un laps de temps donné.

```js
$window.scroll($.throttle(250, maFonction));
```

## JavaScript

Les éléments HTML animés doivent avoir un attribut `data-anim="anim-class"`.

```js
// windowHeightPadded is window's height minus a ratio.
var $window  = $(window),
    windowHeightPadded = $window.height() * 0.9;

/**
 * Execute animations during scroll with "throttle" which limits functions'
 * calls.
 */
app.animations = function() {

  app.animate(); // First launch.
  $window.scroll($.throttle(250, app.animate));

};

/**
 * Finds and plays animations.
 * Elements must have a data-anim="anim-class" attribute.
 */
app.animate = function() {

  var scrolled = $window.scrollTop();

  $('[data-anim]').each(function() {

    var $this     = $(this),
        offsetTop = $this.offset().top;
    var animName  = $this.data('anim');

    // Compensate translate.
    if (animName == 'fade-in-up') {
      offsetTop = offsetTop - $this.outerHeight();
    }

    if (scrolled + windowHeightPadded > offsetTop) {
      $(this).addClass(animName);
    }

  });

};
```


