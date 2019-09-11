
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

## N'afficher qu'une slide avant le chargement du script.

```scss
.slider:not(.slick-initialized) {

  .slide:not(:first-child) {
    display: none;
  }

}


```

## Hauteur égale de chaque slide.

```scss
.slick-track {
  display: flex !important;
}

.slick-slide {
  height: 100%; // Supprimer cette ligne dans le CSS de slick.
}
```

## Transition cut

`'speed': 0,`