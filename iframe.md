## Code HTML

```html
<iframe src="iframe.html" title="Titre de l'iframe pour l'accessibilité" width="100%" height="500" frameborder="0" allowtransparency="true"></iframe>
```


## Adapter la hauteur de l'iframe à son contenu

```js
// Adapter la hauteur de l'iframe à son contenu (au chargement).
$(window).on('load', function() {
  var $iframe = $('#iframe_id');
  $iframe.css('height', $iframe.contents().find('body').outerHeight());
});
```

### Vanilla JS ( `<iframe onload="calculateIFrameHeight(this)" ...>` )

```js
<script>

  // Adapter la hauteur de l'iframe à son contenu (Au chargement)
  var calculateIFrameHeight = function(iframe) {

    iframe.style.width = '100%';
    iframeContent = iframe.contentDocument.body.scrollHeight;
    iframe.style.height = iframeContent + 10 + 'px';

    // Ajuster pour IE
    window.setTimeout(function() {

      iframeContent = iframe.contentDocument.body.scrollHeight;
      iframe.style.height = iframeContent + 10 + 'px';

    }, 1);

  };

</script>
```

## Responsive avec iframe

* [[iframe-Ratio]]
