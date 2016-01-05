## Installation

* [[Installation de SASS/Compass]] et des plugins

## Syntaxe

* SASS doit générer un CSS identique à un CSS écrit sans SASS, les [[Guidelines CSS]] s'appliquent également.
* Décomposer en plusieurs fichiers les plus petits possibles.
* Les fichiers partials sont nommés `_partial.scss`, c'est une convention.
* Éviter d'utiliser les styles en cascade, et d'avoir une profondeur importante.
* Les préfixes (`-webkit`, `-moz` etc...) doivent être insérés via des @mixins ou en "post css".
* Commenter le code. Les commentaire avec la syntaxe `// Commentaire` sont ignorés à la compilation.
* Utiliser les variables pour les couleurs, les font-stack.
* Intégrer les _media-queries_ dans les règles. La maintenance est facilité car les sélecteur ne sont plus dupliqué à plusieurs endroits dans le code ou dans des fichiers différents.

> Source http://css-tricks.com/sass-style-guide/
> [sass-guidelin.es](http://sass-guidelin.es/)

## Arborescence du dossier `scss/`

* Utiliser [cette arborescence de base](https://github.com/cyril-lamotte/frontend/tree/master/boilerplate/assets/scss)


## Snippets

* [[SASS - Boucle each]]
* [[mixins Compass]]
* [[SASS - Bootstrap]]


## Désactiver la conversion SVG en augmentant le seuil de l'option à 100%

```scss
$svg-gradient-shim-threshold: 100;
```