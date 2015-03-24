## Installation

> Sources : [Github](https://github.com/woothemes/flexslider)


```html
<script src="assets/js/plugins/jquery.flexslider-min.js"></script>
```

```html
<link rel="stylesheet" href="assets/css/plugins/flexslider.css" />
```

> Si c'est un projet SASS, renommer `flexslider.css` en `_flexslider.scss`



## Markup

```html
<div class="flexslider">
  <ul class="slides">
    <li>
      [...]
    </li>
    <li>
      [...]
    </li>
    <li>
      [...]
    </li>
  </ul>
</div>
```

> Des `div` aussi peuvent être utilisés à la place d'un `ul li`


## JavaScript

```js
$(window).load(function() {

  // Carousel
  // http://www.woothemes.com/flexslider/
  $('.flexslider').flexslider({
    animation: 'slide',
    animationLoop: false,
    smoothHeight: true,
    slideshow: false,
    animationSpeed: 500,
    controlNav: true,
    prevText: 'Précédent',
    nextText: 'Suivant'
  });

});
```

> Plus d'options : http://www.woothemes.com/flexslider/