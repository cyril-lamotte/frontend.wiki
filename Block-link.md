## Activer un lien en cliquant sur un div parent.

```html
<div>
  <a href="#">Lorem ipsum</a>
</div>
```

```js

/**
 * Makes parent clickable
 * @param {object} $parent - Cliquable parent
 */
var blockLink = function($parent) {

  // Do nothing if there is no link
  if( ! $parent.find('a').length )
    return;

  // Active link on click on the block
  $parent.addClass('block-link').click(function(event) {

    $(this).find('a').first().trigger('click');

  }).find('a').click(function(event) {

    event.preventDefault();
    event.stopPropagation();

    // Don't follow the links if event is triggered by the middle button
    if(event.which != 2 && $(this).attr('target') != "_blank") {

      if( $(this).attr('href').indexOf('#') != -1 )
        return false;

      location.href = $(this).attr('href');
    }

    if ($(this).attr('target') == "_blank") {
      window.open($(this).attr('href'), '_blank');
    }

  }).bind('focus blur', function() {
    $(this).parents('div.block-link').toggleClass('block-link-focus');
  });

};
```

```js
app.ui.blockLink( $('div.news-inner') );
```