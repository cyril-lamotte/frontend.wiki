### Conventions

* Balises, attributs et valeurs sont notés en minuscules, les valeurs d’attributs sont
entourées de guillemets doubles.
* Indentation du  code avec des `tabulations`.
* Notation des classes/id en anglais
* Les `div` fermants sont commentés :

```html
<!--Header-->
<div class="header">
  […]
</div><!--/header-->
```


### Qualité & performances

* La déclaration du type de document (DTD) à utiliser est celle de l’HTML 5 : `<!DOCTYPE html>`
* Aucune balise de présentation n’est utilisée (_i_, _b_, _u_, _font_ etc.).
* Utiliser les notations raccourcies d'HTML5 pour les balises `<script>`, `<meta>`, et `<link>` ([exemple](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/layout.html))
* Insérer les [feuilles de styles dans l’entête](http://developer.yahoo.com/performance/rules.html#css_top).
* [Insérer les scripts en bas de page](http://developer.yahoo.com/performance/rules.html#js_bottom)  (exception : modernizr)
* [Réduire le nombre d’éléments dans le DOM](http://developer.yahoo.com/performance/rules.html#min_dom)

### Qualité & Accessibilité

* Chaque page produite est valide selon la DTD sélectionnée. Le [http://validator.w3.org/#validate_by_input](Validateur w3c)
est l’outil de contrôle de référence.
* La structuration du code respecte la sémantique du contenu (Utilisation de `h` pour les titres,
`ul` pour les listes etc...).
* La structure des titres est cohérente et pertinente, sans saut de niveau de titre (voir [headings map pour Firefox](https://addons.mozilla.org/fr/firefox/addon/headingsmap/)
* Aucun attribut de présentation n’est utilisé (_width_, _bgcolor_ etc.).

* Les textes en majuscule doivent être gérés avec `text-transform : uppercase;`
sous peine de voir les lecteurs d’écran prononcer les lettres une par une (T-E-X-T-E E-N…)
au lieu de l’énoncer normalement.

```html
  <h3>TEXTE EN MAJUSCULES INCORRECT</h3>
  <h3>Texte en majuscules correct</h3> (+ uppercase en CSS)
```

> Les sigles sont écris en majuscules mais sont balisés avec `abbr`.

* Les liens vers des fichiers en téléchargement doivent être codés avec un title
reprenant l’intitulé, le format, le poids et l’indication de nouvelle fenêtre :
> Le mieux étant d'afficher ces informations dans l'intitulé du lien.

```html
<a href="#" title="Mon document - Format PDF, 42ko, nouvelle fenêtre" target="_blank">Mon document</a>
```

* Chaque champ de formulaire est associé à une étiquette (qui peut-être masquée de façon accessible).

```html
<label for="id" class="is-hidden">Label</label>
```

```css
.is-hidden { position: absolute; left: -9999px; top: 0; }
```

* Une balise _form_ enveloppe chaque formulaire.
* Les ensembles de cases à cocher / boutons radio sont rassemblés dans une balise _fieldset_ (accompagnée de la balise _legend_).
* Si un picto est utilisé comme bouton de validation, l'input type image doit être utilisé (ou button type="submit" avec une balise image à l'intérieur)


### Liens dans les maquettes

* L'attribut `href` des liens doit être "#" : `<a href="#">Lien</a>`
* Pour faciliter la navigation dans les pages, le lien du logo dans le header des pages doit pointer vers `index.html`
## Drupal

### Prévoir les onglets d'admin

### Page active
Dans un menu de navigation, utiliser la classe « active » pour les liens indiquant la page courante.

### Pair / Impair
Pour appliquer un style une fois sur deux, utiliser les classes « odd » / « even » (Ex : Alternance de couleur sur les lignes d’un tableau)

### Ne pas utiliser
Certains noms de classe sont déjà utilisés par Drupal, il ne faut donc pas les utiliser dans les intégrations.

Liste non exhaustive par ordre alphabétique :

```html
home
logged-in
menu
```





## Outils

* [Validateur W3C](http://validator.w3.org/)
* [HTML Validator pour Firefox](http://users.skynet.be/mgueury/mozilla/)