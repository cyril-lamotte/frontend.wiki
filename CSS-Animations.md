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
  animation-name: <single-animation-name>, <single-animation-name>;

  /* Durée */
  animation-duration: 8s, 10s;

  /* Méthode d'interpolation : linear|ease|ease-in|ease-out|ease-in-out|step-start|step-end|steps(int,start|end)|cubic-bezier(n,n,n,n)|initial|inherit */
  animation-timing-function: ease;

  /* Sens : normal | reverse | alternate | alternate-reverse; */
  animation-direction: normal;

  /* Nombre d'itération : infinite | number; */
  animation-iteration-count: infinite;

  /* Retard */
  animation-delay: 0s;

  /* Comportement après les itérations : none | forwards | backwards | both */
  animation-fill-mode: none;

  /* Lecture de l'animation: running | paused */
  animation-play-state : running;

}
```

### Notation raccourcie

```css
.animation-example {
  animation: <single-animation-name> || <time> || <single-animation-timing-function> || <single-animation-iteration-count> || <single-animation-direction> || <single-animation-fill-mode> || <single-animation-play-state>
}
```


## Helpers

```css
/* -----------------------------------------------------------------------------
   Delayed animations
----------------------------------------------------------------------------- */

.anim-delayed-100ms { animation-delay: 100ms; }
.anim-delayed-200ms { animation-delay: 200ms; }
.anim-delayed-300ms { animation-delay: 300ms; }
.anim-delayed-1s { animation-delay: 1s; }
.anim-delayed-2s { animation-delay: 2s; }
.anim-delayed-3s { animation-delay: 3s; }
.anim-delayed-4s { animation-delay: 4s; }
.anim-delayed-5s { animation-delay: 5s; }


/* -----------------------------------------------------------------------------
   Play-state control
----------------------------------------------------------------------------- */

.anim-run { animation-play-state : running !important; }
.anim-pause { animation-play-state : paused !important; }
```


## Exemples

```css
.stripes {
  animation-name: stripes;
  animation-duration: 700ms;
  animation-timing-function: ease-out;
  animation-direction: normal;
  animation-iteration-count: 1;
  animation-fill-mode: forwards;
  animation-delay: 0.5s;
}

/* Animation definition */
@keyframes stripes {
  to { transform: rotateZ(-12deg); }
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


