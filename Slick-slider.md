
http://kenwheeler.github.io/slick/

## Slick & flex

Si le slider est enfant d'un élément flex, il peut s'agrandir anormalement.
Ajouter ```min-width: 0;``` sur le flex-item parent.

> The solution is to add min-width: 0px; on the flex children and their expansion will be restricted to the overall layout. 

## Options basiques

```js
$(this).slick({
  infinite: false,
  slidesToShow: 3,
  slidesToScroll: 3,
  autoplay: false,
  autoplaySpeed: 5000,
  arrows: true,
  prevArrow: '<button type="button" class="slick-prev" title="Photos précédentes"><span>Photos précédentes</span></button>',
  nextArrow: '<button type="button" class="slick-next" title="Photos suivantes"><span>Photos suivantes</span></button>',
  dots: true
});
```

## Hauteur égale de chaque slide.

```js
$(this).slick()
  .on('setPosition', function (event, slick) {
    slick.$slides.css('height', slick.$slideTrack.height() + 'px');
  });
```