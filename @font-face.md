## @font-face

```css
@font-face {
  font-family: "lorem";
  font-weight: bold;
  src: url('../fonts/lorem/lorem.eot'); /* IE9 Compat mode */
  src: url('../fonts/lorem/lorem.eot?') format('eot'),
       url('../fonts/lorem/lorem.woff') format('woff'),
       url('../fonts/lorem/lorem.woff2') format('woff2');
}
```

> Actuellement (02/2015), 3 formats sont nécessaires : woff, woff2, et eot (IE8+)


## Navigateurs/Systèmes à tester pour couvrir la majorité des rendus de polices possibles

* FF3.6
* IE8 + WinXP (Cleartype)
* IE9 + Win7 (DirectDraw + Cleartype)
* Mac


## Ajouter un contour sur les polices (A pour effet de lisser - Webkit uniquement)

```css
-webkit-text-stroke-width: 0.5px;
```


## Générateurs de fonts

* [Font squirrel](http://www.fontsquirrel.com/tools/webfont-generator)
* [freefontconverter](http://www.freefontconverter.com)
* [ttf 2 eot](http://www.kirsle.net/wizards/ttf2eot.cgi)
* [otf 2 woff](http://orionevent.comxa.com/otf2woff.html)