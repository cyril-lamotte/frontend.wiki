## Activer le défilement doux natif (Chrome / Edge)

Fonctionne sur les ancres.

```css
html {
  scroll-behavior: smooth;
}
```

## Effet naturel de défilement (avec inertie)

Plugin custom scroller : http://manos.malihu.gr/jquery-custom-content-scroller/

```css
.overflow {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

## Scroll par JavaScript

```js
// Scroll principal (1000 = hauteur à scroller en px / 300 = Durée en millisecondes)
$('body, html').animate({ scrollTop: 1000 }, 300);
$('#id').animate({ scrollTop: 1000 }, 300);
```

```js
// Smooth scrool.
$toc.find('a').on('click', function(event) {
  event.preventDefault();
  var targetOffset = $($(this).attr('href')).offset().top - 98;
  $('body, html').animate({ scrollTop: targetOffset }, 150);
});
```

## Voir aussi

- [Ancres HTML](Ancres-HTML)


## Custom scroll

> Note: Attention, `-webkit-overflow-scrolling: touch;` sur un parent provoque l'annulation du style.

```css
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background-color: #dadada;
  border-radius: 0;
}

::-webkit-scrollbar-thumb {
  color: #fff;
  background-color: #aaa;
  border-radius: 0;
}
```
