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
app.ui.blockLink = function(parent) {


  $('body').on('click.bl', parent +' a', function(event) {

    event.stopPropagation();

    // Don't follow the links if event is triggered by the middle button
    if(event.which != 2 && $(this).attr('target') != "_blank")
      location.href = $(this).attr('href');

    if ($(this).attr('target') == "_blank") {
      window.open($(this).attr('href'), '_blank');
    }

  }).on('focus.bl blur.bl', parent +' a', function(event) {

    $(this).parents('div.block-link').toggleClass('block-link-focus');

  });


  // Active link on click on the block
  $('body').on('click.bl', parent, function(event) {

    // Do nothing if there is no link
    if( ! $(this).find('a').length )
      return;

    $(this).find('a').first().trigger('click.bl');

    event.stopPropagation();

  }).on('mouseenter.bl', parent, function(event) {
    
    // Do nothing if there is no link
    if( ! $(this).find('a').length )
      return;

    $(this).addClass('block-link');

  });

};
```

```js
app.ui.blockLink( 'div.content-block' );
```