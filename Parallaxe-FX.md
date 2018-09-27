Exemple de script (à adapter)

```js
/**
 * Enable parallaxe FX for tiles.
 */
app.parallaxe = function() {

  if (Modernizr.mq('only screen and (min-width: 768px)')) {
    return false;
  }

  var $window = $(window);
  var inertie = 0.1;
  var transY;
  var screenHeight = (window.innerHeight || document.documentElement.clientHeight);

  $window.on('scroll', function() {

    var $wrap = $('.content-box--img .pict-wrap');

    $wrap.each(function(i, el) {

      var $el = $(el);

      if (!app.isInViewport(el)) {
        $el.removeClass('is-in-viewport');
        transY = 0;
        return;
      }

      var bounding = el.getBoundingClientRect();
      $el.addClass('is-in-viewport');
      transY = ((screenHeight - bounding.top) * inertie);
      $el.find('> img').css('transform', 'translateY(calc(-50% + ' + transY + 'px)) translateX(-50%)');

    });

  });

};


/**
 * Determine if the specified DOM object is in the viewport.
 *
 * @param {Object} el - DOM object
 * @returns {Bool} True if element is in the viewport.
 */
app.isInViewport = function(el) {

  var bounding = el.getBoundingClientRect();

  // is above.
  if (bounding.top + bounding.height <= 0) {
    return false;
  }

  var screenHeight = (window.innerHeight || document.documentElement.clientHeight);

  // is bellow.
  if (bounding.top > screenHeight) {
    return false;
  }

  // is in the viewport.
  return true;
};
```