## Installation

* [[Installation de SASS/Compass]]

## Arborescence du dossier *SCSS/*

Fichier ou dossier | Description
-------------------|------------
[style.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style.scss) | Génère la css principale `style.css`, importe toutes les bibliothèque (ex: Compass)
[print.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/print.scss) | Génère la css d'impression `print.css`
[partials/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/) | Contient les SCSS inclus
[partials/_theme.scss](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/_theme.scss) | Variables du site (couleurs / polices / breakpoints...)
[partials/general/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/general/) | Styles globaux
[partials/helpers/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/helpers/) | Helpers : grille, clearfix, alignements...
[partials/pages/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/pages/) | Styles spécifiques à une pages ou un modules
[partials/ui/](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/ui/) | Éléments d'interface récurrents (Boutons, blocs...)
[partials/vendors](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/partials/vendors/) | Mixins tierce partie


## Bonnes pratiques

> SASS doit généré un CSS identique à un CSS écrit sans SASS.

* Éviter d'utiliser les styles en cascade si ce n'est pas nécessaire.

