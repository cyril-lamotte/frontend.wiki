* [Base64-encoder](http://jpillora.com/base64-encoder/) &mdash; Encodeur d'images en base64
* [Article sur CSS-tricks](http://css-tricks.com/data-uris/)
* [Article sur Alsacréations](http://www.alsacreations.com/article/lire/1439-data-uri-schema.html)

Exemple :

```css
.image {
	background: url(data:image/gif;base64,R0lGODlhEAAQAMQAAORHHOVSKudfOulrSOp3WOyDZu6QdvCchPGolfO0o/XBs/fNwfjZ0frl3/zy7////wAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACH5BAkAABAALAAAAAAQABAAAAVVICSOZGlCQAosJ6mu7fiyZeKqNKToQGDsM8hBADgUXoGAiqhSvp5QAnQKGIgUhwFUYLCVDFCrKUE1lBavAViFIDlTImbKC5Gm2hB0SlBCBMQiB0UjIQA7)
	no-repeat
	left center;
}
```

> Cette technique offre un gain de performance (moins de requêtes HTTP), mais doit être limitée aux images inférieures 4ko (poids d'une requête HTTP).

> Compatibilité : IE8+
