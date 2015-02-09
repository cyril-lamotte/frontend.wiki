## Pourquoi la police de la maquette HTML est différente de la maquette graphique ?

La police utilisée est identique au PSD.
Un lissage des polices, qui offre un aspect différent, est appliqué sur les maquettes graphiques avec **Photoshop**. C'est juste un réglage sur le logiciel mais cet effet n'est pas reproductible dans un navigateur.

Le rendu des polices dans le navigateur est le fruit de multiple facteurs :
* Type et version du système d'exploitation
* Paramétrage du système d'exploitation
* Navigateur

> En savoir plus : [About Text Rendering in Windows Internet Explorer 9](http://msdn.microsoft.com/en-us/library/hh237264(v=vs.85).aspx)

## Navigateurs/Systèmes à tester pour couvrir la majorité des rendus de polices possibles

* FF3.6
* IE8 + WinXP (Cleartype)
* IE9 + Win7 (DirectDraw + Cleartype)
* Mac

### Page de test de police

* [WebFontSpecimen](http://webfontspecimen.com)
* [Polices communes Mac - Windows](http://www.ampsoft.net/webdesign-l/WindowsMacFonts.html)


## Ajouter un contour sur les polices (A pour effet de lisser - Webkit uniquement)

```css
-webkit-text-stroke-width: 0.5px;
```


## Générateurs de fonts

* [Font squirrel](http://www.fontsquirrel.com/tools/webfont-generator)
* [freefontconverter](http://www.freefontconverter.com)
* [ttf 2 eot](http://www.kirsle.net/wizards/ttf2eot.cgi)
* [otf 2 woff](http://orionevent.comxa.com/otf2woff.html)