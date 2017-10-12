Durant le chargement, pour éviter d'avoir un affichage sans texte (en attendant le chargement des fonts), appliquer les étudier les options suivantes.

## CSS avec `font-display`

```css
@font-face {
  font-family: "Roboto";
  src: url("../fonts/Roboto/Regular/Roboto-Regular.woff2"), url("../fonts/Roboto/Regular/Roboto-Regular.woff");
  font-weight: normal;
  font-style: normal;
  font-display: swap; // Display other font during loading.
}
```

## Link

```html
<!--Preload font to prevent FOUT-->
<link rel="preload" href="assets/fonts/Roboto/Regular/Roboto-Regular.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="assets/fonts/Roboto/Bold/Roboto-Bold.woff2" as="font" type="font/woff2" crossorigin>
```

> Compatible avec Firefox / Chrome / Android (58% Octobre 2017)

## JavaScript

```js
<!--JS preload-->
<script>
  if ('FontFace' in window) {
    var myfontReg = new FontFace(
      'Roboto',
      'url(assets/fonts/Roboto/Regular/Roboto-Regular.woff2)',
      {
        style: 'normal',
        weight: '400',
      }
    );

    var myfontBold = new FontFace(
      'Roboto',
      'url(assets/fonts/Roboto/Bold/Roboto-Bold.woff2)',
      {
        style: 'normal',
        weight: 'bold',
      }
    );

    myfontReg.load().then(function() {
      document.fonts.add(myfontReg);
    });

    myfontBold.load().then(function() {
      document.fonts.add(myfontBold);
    });
  }
</script>
```

> Le support est un peu plus important (85% en Octobre 2017)

