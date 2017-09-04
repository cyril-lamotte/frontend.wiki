## Ressources

* https://abouolia.github.io/sticky-sidebar/


## Appel du plugin

```js
$(document).ready(function() {

  $('.exemple').fixedElement({
    yOffset: 0,
    follow: $('.content')
  });

});
```


## CSS

```css
/* -----------------------------------------------------------------------------
   Fixed Element
----------------------------------------------------------------------------- */

.fixed-element {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
}

.fixed-element__placeholder {
  display: none;
}

.fixed-element__placeholder--is-active {
  display: block;
}

```

> Note : Sans définir de `left` ou `right`, l'élément sera position en par rapport à son parent.
