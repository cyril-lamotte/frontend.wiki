## Technique #1

Les images sont chargées après l'évènement `load`.

```html
<img data-src="qrcode.jpg" class="js-lazy" alt="">
```

```js
<!--Image lazy loading-->
<script>
window.addEventListener('load', function(){
  var images = document.querySelectorAll('.js-lazy');
  for (var i = 0; i < images.length; i++) {
    if (images[i].getAttribute('data-src')) {
      images[i].setAttribute('src', images[i].getAttribute('data-src'));
    }
  }
}, false);
</script>
```