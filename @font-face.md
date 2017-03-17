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
// Compass syntax
@include font-face("Open Sans", font-files("OpenSans/opensans-bold-webfont.woff2", "OpenSans/opensans-bold-webfont.woff", "OpenSans/opensans-bold-webfont.ttf"), "OpenSans/opensans-bold-webfont.eot", bold, normal);
```

### Périmètre de test pour les polices

* Firefox 3.6
* IE8 + WinXP (Cleartype)
* IE9 + Win7 (DirectDraw + Cleartype)
* Mac

> Actuellement (02/2015), 3 formats sont nécessaires : woff, woff2, et eot (IE8+)
> Navigateurs/Systèmes à tester pour couvrir la majorité des rendus de polices :




## Ajouter un contour sur les polices

```css
-webkit-text-stroke-width: 0.5px;
```

> A pour effet de lisser - _Webkit uniquement_

## Générateurs de fonts

* [Font squirrel](http://www.fontsquirrel.com/tools/webfont-generator)
* [freefontconverter](http://www.freefontconverter.com)
* [ttf 2 eot](http://www.kirsle.net/wizards/ttf2eot.cgi)
* [woff to woff2](https://everythingfonts.com/woff-to-woff2)

## Générer une police d'icones

* [fontastic.me](http://fontastic.me)


## Pourquoi la police de la maquette HTML est différente de la maquette graphique ?

La police utilisée est identique au PSD.
Un lissage des polices, qui offre un aspect différent, est appliqué sur les maquettes graphiques avec **Photoshop**. C'est juste un réglage sur le logiciel mais cet effet n'est pas reproductible dans un navigateur.

Le rendu des polices dans le navigateur est le fruit de multiple facteurs :
* Type et version du système d'exploitation
* Paramétrage du système d'exploitation
* Navigateur

> En savoir plus : [About Text Rendering in Windows Internet Explorer 9](http://msdn.microsoft.com/en-us/library/hh237264(v=vs.85).aspx)



## Polices websafe

* Font websafe - Ne nécessitent pas de téléchargement (performance++) : http://www.w3schools.com/cssref/css_websafe_fonts.asp

* Sinon, police libre https://www.google.com/fonts en s'assurant d'avoir les caractères latin, ne pas utiliser plus de 3 versions de polices grand max [ex: regular / bold / light]. (sinon performances --).

* Éviter plus de 3 polices différentes à télécharger (version comprises) sinon performances --.
