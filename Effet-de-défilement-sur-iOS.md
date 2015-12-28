

```css
.overflow {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

> Flèches (alternative au mouvement)

```js
$('button.index-move').click(function (event) {

  var $scroll = $('#letters');
  var currentScroll = $scroll.scrollLeft();

  if( $(this).attr('id') == 'move-to-right' ) {
    $scroll.animate({ scrollLeft: currentScroll + 200 }, 300);
  }

  if( $(this).attr('id') == 'move-to-left' ) {
    $scroll.animate({ scrollLeft: currentScroll - 200 }, 300);
  }

});
```