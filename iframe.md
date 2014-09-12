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

## Responsive avec iframe

* [Responsive avec iframe](http://mobile.smashingmagazine.com/2014/02/27/making-embedded-content-work-in-responsive-design/)
