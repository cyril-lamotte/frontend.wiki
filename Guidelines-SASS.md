## Syntaxe

* SASS doit générer un CSS identique à un CSS écrit sans SASS.
* Décomposer en plusieurs fichiers les plus petits possibles.
* Les fichiers secondaires sont préfixés avec un _underscore_ ex : `_partial.scss`
* Éviter d'avoir une profondeur importante.
* Les préfixes (`-webkit`, `-moz` etc...) doivent être insérés via _postcss_.
* Commenter le code. Les commentaire avec la syntaxe `// Commentaire` sont ignorés à la compilation.
* Utiliser les variables pour les couleurs, les font-stack.
* Intégrer les _media-queries_ dans les règles. La maintenance est facilité car les sélecteurs ne sont plus dupliqués à plusieurs endroits dans le code ou dans des fichiers différents.


***


* Source : http://css-tricks.com/sass-style-guide
* [sass-guidelin.es](http://sass-guidelin.es/)
* [sassdoc.com](http://sassdoc.com) - Générer de la documentation SASS

## Arborescence du dossier `scss/`

* Utiliser [cette arborescence de base](https://github.com/cyril-lamotte/base/tree/master/sources/scss)


## Notation BEM &__element

Je l'ai utilisée durant un moment, mais je suis revenu en arrière car :
- Elle n'apporte aucun bénéfice à l'utilsateur final
- Elle complexifie le SCSS en ajoutant des niveaux qui nuisent à la lisibilité du code.
- Pour le dev, celà empêche de faire des recherche sur les classes que l'on trouve dans l'HTML, ici, impossible de faire une recherche de "block__element", présente dans l'HTML.

Pour ces raisons je préfére éviter cette notation.



## Snippets

* [[SASS - Boucle each]]

