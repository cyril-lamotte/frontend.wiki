> Source : http://blog.froont.com/9-basic-principles-of-responsive-web-design/

## `<meta>` dans le `<head>` HTML

```html
<meta name="viewport" content="initial-scale=1.0">
<meta name="format-detection" content="telephone=no">
```

> [Voir l'exemple](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/layout.html)


## Breakpoints

Ci-dessous les _points de ruptures_ principaux. Si nécessaires, des points de ruptures intermédiaires peuvent être ajoutés.

Taille d'écrans                 | Largeurs en px
--------------------------------|---------------
Très petits écrans / Smartphone | < 768px
Petits écrans / Tablettes       | ≥ 768px
Écrans moyens / Bureaux         | ≥ 992px
Écrans larges / Grand bureaux   | ≥ 1200px

> Les données sont basées sur la référence de bootstrap (http://getbootstrap.com/css/#responsive-utilities)

## media-queries

* Syntaxe des [[media-queries]]


## Pratiques

Le _Responsive Design_ est une adaptation de la mise en page selon différents paramètres, la largeur de l'écran est celui le plus couramment utilisé.

![Principe du Responsive Design](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/mockups/responsive-design.png)


* Pour du mobile, étirer les images de contenu à 100%.
* Travailler avec le flow, et éviter le positionnement statique :
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/04_Flow-vs-Static-2.gif)
* Utiliser des unités relatives
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/02_Relative-Units-vs-Static-Units-1.gif)
* Regrouper les éléments
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/05_Nested-vs-Not-Nested-1.gif)

## Mauvaises pratiques

* Ne pas utliser `word-break: break-all;` qui coupe les mots au milieu (incorrect en Français).


## Internet explorer ≤ 8

Le RWD est compatible à partir d'IE9 (http://caniuse.com/#feat=css-mediaqueries).
Pour les anciennes version d'IE, mettre un `min-width` sur le _wrapper_ du site pour éviter le redimensionnement. Inutile de surcharger les utilisateurs d'anciennes version avec des scripts comme Respond.js, il n'y a pas de tablette/smartphone sous IE8.

## Outils de test de résolution / pixel ratio

- [mqtest.io](http://mqtest.io)
