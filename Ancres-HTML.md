## Récupérer l'ancre dans l'URL

```js
// Get URL anchor
var anchor = window.location.hash;
anchor = anchor.substring(1, anchor.length);
```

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