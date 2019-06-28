> Se fait maintenant facilement avec `flexbox`.

## HTML

```html
<div class="text-wrapper">
  <span>Lorem ipsum</span>
</div>
```

> Un espace doit être présent autour du span pour IE7

- [Centrage vertical](https://codepen.io/cyril-lamotte/pen/ZXMLGK)

## CSS

```css
/* -----------------------------------------------------------------------------
   Verticalement centering
----------------------------------------------------------------------------- */

.text-wrapper {
  /* Appliquer une hauteur et une hauteur de ligne égales */
  line-height: 150px;
  height: 150px;
}

.text-wrapper span {
  /* Rétablir la hauteur de ligne, et passer en inline-block, centré */
  line-height: 1.5;
  display: inline-block;
  vertical-align: middle;
}
```

> **Exemple :** [Centrage vertical](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/templates/vertical-centering.html)


> **Source :** [Comment centrer verticalement sur tous les navigateurs ?](http://www.alsacreations.com/tuto/lire/1032-comment-centrer-verticalement-sur-tous-les-navigateurs.html)