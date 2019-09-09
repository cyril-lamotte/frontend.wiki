## Font stacks

```css
/* Sans-serif */
font-family: Arial, Helvetica, sans-serif;

/* Serif */
font-family: 'Times New Roman', Times, Georgia, serif;
```

## @font-face declaration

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

```scss
// SASS mixin
@include font-face('Open Sans', (url("../fonts/OpenSans/opensans-regular-webfont.woff2"), url("../fonts/OpenSans/opensans-regular-webfont.woff"), url("../fonts/OpenSans/opensans-regular-webfont.ttf")), "../fonts/OpenSans/opensans-regular-webfont.eot", normal, normal);
```

### Périmètre de test pour les polices

* Firefox 3.6
* IE8 + WinXP (Cleartype)
* IE9 + Win7 (DirectDraw + Cleartype)
* Mac

> Actuellement (04/2017), formats sont nécessaires : woff, woff2 (IE9 est compatible woff).


## Ajouter un contour sur les polices

```css
-webkit-text-stroke-width: 0.5px;
```

> A pour effet de lisser - _Webkit uniquement_

## Générateurs de fonts

* [Transfonter](https://transfonter.org/)
* [web-font-generator](https://www.web-font-generator.com)
* [woff to woff2](https://everythingfonts.com/woff-to-woff2)
* [fontsquirrel](https://www.fontsquirrel.com/tools/webfont-generator)

## Générer une police d'icones

* [fontastic.me](http://fontastic.me)
* [FontDrop : Voir le contenu d'une police](https://fontdrop.info/)


## Pourquoi la police de la maquette HTML est différente de la maquette graphique ?

La police utilisée est identique au PSD.
**Photoshop** applique un lissage des polices, qui offre un aspect différent/amélioré. C'est un réglage sur le logiciel mais cet effet n'est pas reproductible dans un navigateur.

Le rendu des polices dans le navigateur est le fruit de multiple facteurs :
* Type et version du système d'exploitation
* Paramétrage du système d'exploitation
* Navigateur

> En savoir plus : [About Text Rendering in Windows Internet Explorer 9](http://msdn.microsoft.com/en-us/library/hh237264(v=vs.85).aspx)



## Polices websafe

* Font websafe - Ne nécessitent pas de téléchargement (performance :chart_with_upwards_trend:) : http://www.w3schools.com/cssref/css_websafe_fonts.asp

* Sinon, police libre https://www.google.com/fonts en s'assurant d'avoir les caractères latin, ne pas utiliser plus de 3 versions de polices grand max [ex: regular / bold / light]. (sinon performances :chart_with_downwards_trend:).

* Éviter plus de 3 polices différentes à télécharger (version comprises) sinon performances :chart_with_downwards_trend:.
