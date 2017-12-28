
## Déclencher des animations au scroll

[[Animations CSS au scroll]]


## Performances avec JavaScript et `throttle`

> Pour lancer des animations au `resize` ou au `scroll`, utiliser "[throttle](https://github.com/cowboy/jquery-throttle-debounce)" qui permet de ne déclencher une fonction qu'une seule fois dans un laps de temps donné.

```js
$window.scroll($.throttle(250, maFonction));
```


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
  animation: <single-animation-name> || <time> || <single-animation-timing-function> || <single-animation-iteration-count> || <single-animation-direction> || <single-animation-fill-mode> || <single-animation-play-state>;

  animation: my-animation 500ms ease-out 1 normal forwards;
}
```


## Helpers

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

## Références

- http://www.w3.org/TR/css3-animations/
- http://www.w3.org/TR/css3-transforms/
- [Caniuse CSS3 Animations](http://caniuse.com/#search=css3%20animation)
- [CSS Animation Generator](https://coveloping.com/tools/css-animation-generator)

## Bibliothèques d'effets

- http://daneden.github.io/animate.css/
- http://ianlunn.github.io/Hover/
- http://h5bp.github.io/Effeckt.css/
