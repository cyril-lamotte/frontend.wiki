## Code HTML

```html
<iframe src="iframe.html" title="Titre de l'iframe pour l'accessibilité" width="100%" height="500" frameborder="0" allowtransparency="true"></iframe>
```


## Adapter la hauteur de l'iframe à son contenu

```js
// Adapter la hauteur de l'iframe à son contenu (au chargement)
$(window).load(function(){
  $("#content-iframe").css("height", $("#content-iframe").contents().find("body").outerHeight() + 100 );
});
```

Vanilla JS ( `<iframe onload="calculateIFrameHeight(this)" ...>` )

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

* [Responsive avec iframe](http://mobile.smashingmagazine.com/2014/02/27/making-embedded-content-work-in-responsive-design/)
