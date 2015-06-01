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
app.ui.blockLink = function($parent) {

  // Active link on clic on the parent
  $parent.addClass('block-link').click(function(event) {

    $(this).find('a').first().trigger('click');

  }).find('a').click(function(event) {

    event.stopPropagation();
    location.href = $(this).attr('href');

  }).bind('focus blur', function() {
    $(this).parents('div.block-link').toggleClass('block-link-focus');
  });

};
```

```js
app.ui.blockLink( $('div.news-inner') );
```