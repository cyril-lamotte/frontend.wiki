> Avec `overflow-scrolling: touch`, le scrolling ne s'arrête plus dès que le doigt est levé, il continue de façon dégressive pour un effet plus naturel.

```css
.overflow {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

> Flèches (alternative au mouvement)

```html
<button type="button" class="index-move index-move-right" id="move-to-right"></button>
<button type="button" class="index-move index-move-left" id="move-to-left"></button>
```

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