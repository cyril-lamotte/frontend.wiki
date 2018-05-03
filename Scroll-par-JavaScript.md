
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