
> [Toutes les mixins Compass](http://compass-style.org/index/mixins/)

## Masquer un texte de façon accessible

```scss
@include hide-text;
```

## Clearfix

(avec :after / display: table...)

```scss
@include pie-clearfix;
```

## CSS3

```scss
// Radius / Arrondi
@include border-radius(3px);

// Ombre
@include single-box-shadow(0, 2px, 1px, 0, #9f9f9f, outset);

// Border image
@include border-image(image-url('sprite.png') 2 round);

// Animations / transitions
@include transform(rotate(42deg));
@include transition(all 300ms);

// Modèle de boite
@include box-sizing(content-box);
```
