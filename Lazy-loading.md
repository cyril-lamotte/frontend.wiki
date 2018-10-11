
## Plugin

- [jQuery Lazy](http://jquery.eisbehr.de/lazy/) (Plugin non testé)

## Technique #1

> [Lazy loading](https://developers.google.com/web/fundamentals/performance/lazy-loading-guidance/images-and-video/?utm_source=CSS-Weekly&utm_campaign=Issue-310&utm_medium=email)

Les images sont chargées après l'évènement `load`.

```html
<img data-src="qrcode.jpg" class="js-lazy" alt="">
```

```js
<script>
// Images lazy loading.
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