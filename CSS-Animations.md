## Références

- http://www.w3.org/TR/css3-animations/
- http://www.w3.org/TR/css3-transforms/
- [Caniuse CSS3 Animations](http://caniuse.com/#search=css3%20animation)
- [CSS Animation Generator](https://coveloping.com/tools/css-animation-generator)

## Bibliothèques d'effets

- http://daneden.github.io/animate.css/
- http://ianlunn.github.io/Hover/
- http://h5bp.github.io/Effeckt.css/



> Note : Dans les exemples, uniquement les notations `-webkit` sont utilisées par soucis de clarté. Aujourd'hui seul le préfixe `-webkit` est encore nécessaire (en plus de la notation officielle)

## Appel d'une animation

```css
.animation-example {

  /* Noms des animations */
  -webkit-animation-name: <single-animation-name>, <single-animation-name>;

  /* Durée */
  -webkit-animation-duration: 8s, 10s;

  /* Méthode d'interpolation */
  -webkit-animation-timing-function: ease;

  /* Sens : normal | reverse | alternate | alternate-reverse; */
  -webkit-animation-direction: normal;

  /* Nombre d'itération : infinite | number; */
  -webkit-animation-iteration-count: infinite;

  /* Retard */
  -webkit-animation-delay: 0s;

  /* Comportement après les itérations : none | forwards | backwards | both */
  -webkit-animation-fill-mode: none;

  /* Lecture de l'animation: running | paused */
  -webkit-animation-play-state : running;

}
```

### Notation raccourcie

```css
.animation-example {
  -webkit-animation: <single-animation-name> || <time> || <single-animation-timing-function> || <single-animation-iteration-count> || <single-animation-direction> || <single-animation-fill-mode> || <single-animation-play-state>
}
```


## Helpers

```css
/* -----------------------------------------------------------------------------
   Delayed animations
----------------------------------------------------------------------------- */

.anim-delayed-100ms { -webkit-animation-delay: 100ms; }
.anim-delayed-200ms { -webkit-animation-delay: 200ms; }
.anim-delayed-300ms { -webkit-animation-delay: 300ms; }
.anim-delayed-1s { -webkit-animation-delay: 1s; }
.anim-delayed-2s { -webkit-animation-delay: 2s; }
.anim-delayed-3s { -webkit-animation-delay: 3s; }
.anim-delayed-4s { -webkit-animation-delay: 4s; }
.anim-delayed-5s { -webkit-animation-delay: 5s; }


/* -----------------------------------------------------------------------------
   Play-state control
----------------------------------------------------------------------------- */

.anim-run { -webkit-animation-play-state : running !important; }
.anim-pause { -webkit-animation-play-state : paused !important; }
```


## Exemples

```css
.stripes {
  -webkit-animation-name: stripes;
  -webkit-animation-duration: 700ms;
  -webkit-animation-timing-function: ease-out;
  -webkit-animation-direction: normal;
  -webkit-animation-iteration-count: 1;
  -webkit-animation-fill-mode: forwards;
  -webkit-animation-delay: 0.5s;
}

/* Animation definition */
@-webkit-keyframes stripes {
  to { -webkit-transform: rotateZ(-12deg); }
}
```

```sass
a:hover {
  @include animation-name('anchor-arrow');
  @include animation-duration(600ms);
  @include animation-timing-function(ease-out);
  @include animation-direction(alternate);
  @include animation-iteration-count(infinite);
  @include animation-fill-mode(backwards);
}

/* Animation definition */
@include keyframes(anchor-arrow) {
  to {
    top: 20px;
  }
}
```


