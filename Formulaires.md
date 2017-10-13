## Ressources

- [Forms HTML Living Standard](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html)

## Formulaires courants

- [Login](https://codepen.io/cyril-lamotte/pen/iJdKk)
- [Recherche](https://codepen.io/cyril-lamotte/pen/QqVKJJ)
- [Groupe de champs](https://codepen.io/cyril-lamotte/pen/wrEojb)


## Pour éviter la saisie automatique sur les login/password

```html
<input type="password" [...] autocomplete="new-password">
```

## Types de champs

> [Champs texte](https://codepen.io/cyril-lamotte/pen/PJdWzY)

> [Select ou liste de choix](https://codepen.io/cyril-lamotte/pen/jgxFA)

> [Sélection de fichier](https://codepen.io/cyril-lamotte/pen/lIyck) - [Styler un input file](http://tympanus.net/codrops/2015/09/15/styling-customizing-file-inputs-smart-way/)

> [Radio et checkboxes](https://codepen.io/cyril-lamotte/pen/wrEojb)

> [Date](https://codepen.io/cyril-lamotte/pen/Dfgyo)


## Mention et Champs obligatoires

Indiquer les champs obligatoire avec une image plutôt qu'une astérisque, car la plupart des lecteurs d'écrans l'ignore ([Source dboudreau.tumblr.com](http://dboudreau.tumblr.com/post/80455015929/indicate-required-form-controls-using-image-indicators))

Le message doit être présent avant le formulaire.

> ARIA : Ajouter `aria-required="true"` sur la zone de saisie.

### Checkbox &laquo;&nbsp;CGU&nbsp;&raquo;

```html
<input type="checkbox" value="" name="cb-cgu-1" id="cb-cgu-1" />
<label for="cb-cgu-1" class="label-inline">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam vulputate fringilla orci a tempus. Curabitur tempor ultrices euismod. Sed vel dui dapibus sapien rhoncus elementum sed at elit. Sed venenatis magna quis elit dignissim tempor. Mauris feugiat augue ut mauris consequat</label>
```

### Boutons

```html
<div class="btn-wrap">
  <a href="#" class="btn btn--cancel">Bouton lien</a>
  <input type="submit" name="submit" value="Input submit" />
  <button type="submit">Button</button>
</div><!--/btn-group-->
```
