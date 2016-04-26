## Installation

[ [Sources Github](https://github.com/woothemes/flexslider) | [Documentation](http://www.woothemes.com/flexslider/) ]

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
  <div class="slides">
    <div class="slide">
      [...]
    </div>
    <div class="slide">
      [...]
    </div>
  </div>
</div>
```

> Des `div` aussi peuvent être utilisés à la place d'un `ul li`


## JavaScript

```js
$(window).load(function() {

  // Carousel
  // http://www.woothemes.com/flexslider/
  $('.flexslider').flexslider({
    selector: ".slides > div",
    animation: 'slide',
    animationLoop: false,
    smoothHeight: true,
    slideshow: false,
    animationSpeed: 500,
    controlNav: true,
    directionNav: true,
    itemWidth: 280,
    itemMargin: 15,
    prevText: 'Précédent',
    nextText: 'Suivant'
  });

});
```

> Pour avoir des contrôles personnalisés (Une liste de titres par exemple), utiliser cette option. Le nombre d'éléments doit correspondre au nombre de slides.

```js
manualControls: '.slider__nav button'
```