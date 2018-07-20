## Ressources

- [Forms HTML Living Standard](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html)

## Formulaires courants

- [Login](https://codepen.io/cyril-lamotte/pen/iJdKk)
- [Recherche](https://codepen.io/cyril-lamotte/pen/QqVKJJ)
- [Groupe de champs / fieldset](https://codepen.io/cyril-lamotte/pen/wrEojb)


## Types de champs

> [Champs texte](https://codepen.io/cyril-lamotte/pen/PJdWzY)

> [Select ou liste de choix](https://codepen.io/cyril-lamotte/pen/jgxFA)

> [Sélection de fichier](https://codepen.io/cyril-lamotte/pen/lIyck) - [Styler un input file](http://tympanus.net/codrops/2015/09/15/styling-customizing-file-inputs-smart-way/)

> [Radio, checkboxes et fieldset](https://codepen.io/cyril-lamotte/pen/wrEojb)

> [Date](https://codepen.io/cyril-lamotte/pen/Dfgyo)

> [Boutons](https://codepen.io/cyril-lamotte/pen/gLElo)


## Mention et Champs obligatoires

Indiquer les champs obligatoire avec une image plutôt qu'une astérisque, car la plupart des lecteurs d'écrans l'ignore ([Source dboudreau.tumblr.com](http://dboudreau.tumblr.com/post/80455015929/indicate-required-form-controls-using-image-indicators))

Le message doit être présent avant le formulaire.

> ARIA : Ajouter `aria-required="true"` sur la zone de saisie.


## Pour éviter la saisie automatique sur les login/password

```html
<input type="password" [...] autocomplete="new-password">
```