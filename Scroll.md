> [jQuery scrollTo](https://github.com/flesler/jquery.scrollTo)

## Activer le défilement doux natif (Chrome / Edge)

Fonctionne sur les ancres.

> Cela génère une temporisation au clic, et j'ai rencontré des anomalie sur mobile (12/2018), je déconseille.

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
// Basic.
window.scrollTo(0, 0);

// Smooth.
window.scroll({
  top: 0, 
  left: 0, 
  behavior: 'smooth'
});

// jQuery.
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

## Défilement vers une ancre avec ou sans header fixe

```js
/**
 * Scroll toward anchor with fixed header.
 *
 * @param {String} targetID - Id of the target
 * @param {Int|jQuery Object} offset - jQuery Object or int
 */
app.scrollToTarget = function(targetId, offset) {

  var $target = $(targetId);
  if (!$target.length) {
    return false;
  }

  var scrollDestination = $target.offset().top;

  if (typeof(offset) == 'number') {
    scrollDestination -= offset;
  } else if (offset !== undefined && offset.length) {
    // Manage fixed header height.
    var headerHeight = offset.outerHeight();
    scrollDestination -= headerHeight;
  }

  $('body, html').animate({scrollTop: scrollDestination}, 150);

};
```

## Custom scroll

> Note: Attention, `-webkit-overflow-scrolling: touch;` sur un parent provoque l'annulation du style.

```scss
// Standard (Firefox)
div {
  overflow: auto;
  scrollbar-color: #f00 #00f;
  scrollbar-width: thin;
}
```

```scss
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

```scss
div {
  // IE.
  scrollbar-face-color: $brand;
  scrollbar-arrow-color: $brand;
  scrollbar-track-color: $light-bg;
  scrollbar-shadow-color: $brand;
  scrollbar-highlight-color: $brand;
  scrollbar-3dlight-color: #808080;
  scrollbar-darkshadow-Color: #202020;
}
```

## Voir aussi

- [Ancres HTML](Ancres-HTML)

