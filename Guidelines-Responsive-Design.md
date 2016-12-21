# Qu'est-ce que le _Responsive Web Design_ ?

[Le Responsive Design c'est quoi ?](Le-Responsive-Design-c'est-quoi)

## Compatibilité

Tous les navigateurs modernes sont compatibles. Pour Internet Explorer, le _RWD_ est compatible à partir d'_IE9_ (http://caniuse.com/#feat=css-mediaqueries).

> Pour les anciennes versions d'IE, mettre un `min-width` sur le _wrapper_ du site pour éviter le redimensionnement. Inutile de surcharger les utilisateurs d'anciennes versions avec des scripts comme Respond.js, *il n'y a pas de tablette/smartphone sous IE8*.

# Un peu de technique

## `<meta>` dans le `<head>` HTML

```html
  <!-- Définir le niveau de zoom -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Ne pas autoriser la détection des numéro de téléphone -->
  <meta name="format-detection" content="telephone=no">
```

> :page_facing_up: [Template basique](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/www/_layout.html)


## Breakpoints

Ci-dessous les _points de ruptures_ principaux. Si nécessaires, des points de ruptures intermédiaires peuvent être ajoutés.

Taille d'écrans                 | Largeurs en px
--------------------------------|---------------
Très petits écrans / Smartphone en orientation portrait | < 480px
Grands Smartphones ou en orientation paysage | < 768px
Petits écrans / Tablettes       | ≥ 768px
Écrans moyens / Bureaux         | ≥ 992px
Écrans larges / Grand bureaux   | ≥ 1200px (variable selon créa graphique)

> Les données sont basées sur la référence de bootstrap (http://getbootstrap.com/css/#responsive-utilities)

> [Listing des résolutions par appareil](http://mydevice.io/devices/)

## media-queries

* Syntaxe des [[media-queries]]


## Pratiques

* Pour du mobile, étirer les images de contenu à 100%.
* Travailler avec le flow, et éviter le positionnement statique :
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/04_Flow-vs-Static-2.gif)
* Utiliser des unités relatives
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/02_Relative-Units-vs-Static-Units-1.gif)
* Regrouper les éléments
![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/05_Nested-vs-Not-Nested-1.gif)

## Mauvaises pratiques

* Ne pas utliser `word-break: break-all;` qui coupe les mots au milieu (incorrect en Français).


## Outils de détection de résolution / pixel ratio

- [mqtest.io](http://mqtest.io)



> Source des gif : http://blog.froont.com/9-basic-principles-of-responsive-web-design/

## Ergonomie

### Composants de formulaire standards ou personnalisés ?

Sur les appareils mobile notamment, il est nécessaire de conserver l'usage des composants de formulaire standards (ex : Liste de sélection `<select>`).  En effet chaque système d'exploitation (Android, Windows, Mac OS, iOS) possède sa propre ergonomie à laquelle leurs utilisateurs sont habitués. Il est donc vivement recommandé de conserver l'ergonomie propre au système pour ne pas dérouter les utilisateurs.
De manière générale, les solutions alternatives ont souvent une accessibilité défaillante, et sont toujours perturbantes pour les utilisateurs de technologie d'assistance.
Les solutions OS sont de loin les meilleures solutions et elles s'adaptent à toutes les tailles d'écrans.

### Clic et survol : 1 seule action

Il ne faut pas d'action différente entre le clic et le survol car il n'est pas possible de déterminer si un appareil est tactile ou pas (ordinateur grand écran tactile, ou petite fenêtre format tablette mais sur un ordinateur de bureau) Donc chaque interface devrait être utilisable sans distinction en tactile ou à la souris.

> Ex: Un lien avec une action au clic ET une bulle au survol est une mauvaise idée. Mieux vaut apporter l'information de la bulle directement dans la page. Un utilisateur de tablette pourrait ne pas voir le contenu de la bulle selon son appareil.




## Méthodologie de test

> Le RWD doit être testé sur les appareils concernés (mobile / tablette).

Dans l'usage, l'affichage de la version "tablette" d'un site web peut être réellement utilisée sur un ordinateur par certains utilisateurs (petits écrans ou zoom important), mais la version mobile affichée en bureau est juste une astuce technique pour tester facilement le `responsive design` sans avoir d'appareil sous la main, **il ne s'agit pas d'un cas d'usage réel**.
La version "mobile" est une interface dédiée au tactile et n'a pas vocation à être utilisée avec une souris (même si rien ne l'empêche au final).


