## Installation

* [[Installation de SASS/Compass]] et des plugins

## Syntaxe

* SASS doit générer un CSS identique à un CSS écrit sans SASS, les [[Guidelines CSS]] s'appliquent également
* Les préfixes (`-webkit`, `-moz` etc...) doivent être insérés via des @mixins.
* Éviter d'utiliser les styles en cascade, éviter d'avoir une profondeur > 3.

## Arborescence du dossier `scss/`

* Utiliser [l'arborescence ci-dessous](https://github.com/cyril-lamotte/frontend/tree/master/boilerplate/assets/scss)

Fichier ou dossier | Description
-------------------|------------
[style.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style.scss) | Génère la css principale `style.css`, importe toutes les bibliothèque (ex: Compass)
[print.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/print.scss) | Génère la css d'impression `print.css`
[helpers/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/helpers/) | Styles génériques et réutilisables (grille, clearfix, alignements...)
[style/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/) | Styles spécifique au projet
[style/_basic.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/_basic.scss) | Styles de bases du projet
[style/_form.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/_form.scss) | Style de base des formulaires
[style/_layout.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/_layout.scss) | Mise en page
[style/_theme.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/_theme.scss) | Variables du site (couleurs / polices / breakpoints...)
[style/modules/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/modules/) | Styles spécifiques à une pages ou un modules
[style/modules/common/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/modules/common/) | Éléments récurrents (Header, footer...)
[style/ui/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/ui/) | Éléments d'interface récurrents (Boutons, blocs...)


## Sources

- http://css-tricks.com/sass-style-guide/
