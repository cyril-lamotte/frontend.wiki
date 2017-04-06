## Récupérer l'ancre dans l'URL

```js
// Get URL anchor
var anchor = window.location.hash;
anchor = anchor.substring(1, anchor.length);
```

## Haut de page

> Afficher un bouton "Haut de page" dès que l’utilisateur a fait défilé la fenêtre sur une distance donnée.

```html
<a id="top" name="top">&nbsp;</a>` ou `<div id="top">[...]</div>
```

> L'ancre vide ne fonctionne pas sur iPad

> [Plugin `Back to top`](https://github.com/cyril-lamotte/frontend/tree/master/boilerplate/plugins/custom/jquery.back-to-top)


## Scroll vers une ancre avec ou sans header fixe

```js
/**
 * Scroll toward anchor with fixed header
 * targetID = "#anchor"
 */
function scrollToTarget(targetId)
{
  var headerHeight = $('header').outerHeight();
  var $target = $(targetId);

  if( ! $target.length )
    return;

  var scrollDestination = $target.offset().top - headerHeight;
  $('body, html').animate({ scrollTop: scrollDestination }, 500);
}


/**
 * Scroll toward anchor
 * targetID = "#anchor"
 */
app.ui.scrollToTarget = function(targetId)
{
  var $target = $(targetId);

  if( ! $target.length )
    return;

  var scrollDestination = $target.offset().top;
  $('body, html').animate({ scrollTop: scrollDestination }, 500);
};
```

```js
/**
 * smoothScroll
 */
app.ui.smoothScroll = function() {

  $('#a_nav a').click(function (event) {

    event.preventDefault();
    app.ui.scrollToTarget( $(this).attr('href') );

  });

};
```