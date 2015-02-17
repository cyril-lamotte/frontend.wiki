> Afficher un bouton "Retour vers le haut de page" dès que l’utilisateur a fait défilé la fenêtre sur une distance donnée.


## HTML

```html
<a name="top"></a>
```

```html
<!--Back to top button-->
<div id="back-to-top" class="back-to-top">
  <a href="#top">Haut de page</a>
</div>
```

## CSS

```css
/* -----------------------------------------------------------------------------
   Back to top
----------------------------------------------------------------------------- */

.back-to-top {
  position: fixed;
  bottom: 1em;
  right: 1em;
  z-index: 10;
}

.js .back-to-top {
  opacity: 0;
  filter:alpha(opacity=0);

  -webkit-transition: 1s;
  -moz-transition: 1s;
  transition: 1s;
}

.js .back-to-top-is-visible {
  opacity: 1;
  filter:alpha(opacity=100);
}

.back-to-top > a {
  display: block;
  padding: 0.5em;
  text-align: center;
  text-decoration: none;
  color: #fff;
  background-color: #000;
  opacity: 0.70;
  filter:alpha(opacity=70);

  -webkit-transition: 500ms;
  -moz-transition: 500ms;
  transition: 500ms;
}

.back-to-top > a:hover,
.back-to-top > a:focus,
.back-to-top > a:active {
  opacity: 1;
  filter:alpha(opacity=100);
}
```

## JavaScript

```js
/* -----------------------------------------------------------------------------
   Back to top
----------------------------------------------------------------------------- */

var backToTop = function(options) {

  // Defaults options
  var defaults = {
    target: $('#back-to-top'),
    threshold: 200
  };

  // Merge user's options
  var settings = $.extend({}, defaults, options);


  // Display "top button" after scrolling until threshold
  $(window).scroll(function () {

    var scrollTop = $(window).scrollTop();

    if ( scrollTop > settings.threshold ) {
      settings.target.addClass('back-to-top-is-visible');
    }
    else {
      settings.target.removeClass('back-to-top-is-visible');
    }

  });

};
```

```js
/* Execute code when the DOM is fully loaded */
$(document).ready(function() {

  // Back to top link
  backToTop({
    target: $('a.top'),
    threshold: 200
  });

});

```