## Références

- http://www.w3.org/TR/css3-animations/
- http://www.w3.org/TR/css3-transforms/

### Appel d'une animation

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