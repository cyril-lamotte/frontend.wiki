## Conventions

* Balises, attributs et valeurs sont notés en minuscules, les valeurs d’attributs sont
entourées de guillemets doubles.
* Indentation du  code avec des `tabulations`.
* Notation des classes/id en anglais
* Les `div` fermants sont commentés :

```html
<div class="header">
  […]
</div><!--/header-->
```

### Liens dans les maquettes

* L'attribut `href` des liens doit être "#" : `<a href="#">Lien</a>`
* Pour faciliter la navigation dans les pages, le lien du logo dans le header des pages doit pointer vers `index.html`
* Si possible, câbler les pages entres elles


## Performances

* Utiliser les notations raccourcies d'HTML5 pour les balises `<script>`, `<meta>`, et `<link>` ([exemple](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/layout.html))
* Les balises `<link>` sont insérées [dans l'entête `<head>`](http://developer.yahoo.com/performance/rules.html#css_top) et ont un attribut `media="all"` ou `media="print"`.
* [Insérer les scripts en bas de page](http://developer.yahoo.com/performance/rules.html#js_bottom)  (exception : modernizr ou tout script nécessitant une exécution immédiate)
* [Réduire le nombre d’éléments dans le DOM](http://developer.yahoo.com/performance/rules.html#min_dom)

## Qualité & Accessibilité

### Général

* Les référentiels sont respectés : [Accessiweb HTML5/ARIA](http://www.accessiweb.org/index.php/accessiweb-html5aria-liste-deployee.html) (133 critères répartis dans 13 thématiques et un total de 330 tests) / [RGAA](http://references.modernisation.gouv.fr/rgaa-accessibilite) [http://www.rgaa.net](http://www.rgaa.net)
* Utiliser la déclaration du type de document (DTD) HTML 5 : `<!DOCTYPE html>`
* Chaque page produite est validée par le [Validateur w3c](http://validator.w3.org/#validate_by_input)

### Structuration des pages

* L'entête utilise une balise `header` 
* La zone de pied-de-page est structurée via une balise footer
* Les menus principaux et secondaires utlisent des balise `nav`
* La zone de contenu principal est structurée via une balise main (et unique)
* La balise `article` est utilisé pour un contenu qui peut être considéré de manière indépendante du reste du document.
* La structuration du code respecte la sémantique du contenu (Utilisation de `h` pour les titres,
`ul` pour les listes etc...).

> Voir [Structuration](http://www.accessiweb.org/index.php/accessiweb-html5aria-liste-deployee.html#crit-9-2)

### Formulaires

* Chaque champ de formulaire est associé à une étiquette (qui peut-être masquée de façon accessible).

```html
<label for="id" class="visually-hidden">Label</label>
```

> Yahoo! method : https://developer.yahoo.com/blogs/ydn/clip-hidden-content-better-accessibility-53456.html
```css
.visually-hidden {
  position: absolute !important;
  clip: rect(1px 1px 1px 1px); // IE6, IE7
  clip: rect(1px, 1px, 1px, 1px);
  padding:0 !important;
  border:0 !important;
  height: 1px !important;
  width: 1px !important;
  overflow: hidden;
}
```

* Une balise `<form>` enveloppe chaque formulaire.
* Les ensembles de cases à cocher / boutons radio sont rassemblés dans une balise `<fieldset>` (accompagnée de la balise `<legend>`).
* Si un picto est utilisé comme bouton de validation, l'input type image doit être utilisé (ou `<button type="submit"` avec une balise image à l'intérieur)

### Structuration du contenu

* Aucune balise de présentation n’est utilisée (`i`, `b`, `u`, `font` etc.).
* Aucun attribut de présentation n’est utilisé (_width_, _bgcolor_ etc.).
* Les [[Tableaux]] de données sont structurés, et les [[Tableaux]] de mise en page sont linéarisables.
* La structure des titres est cohérente et pertinente, sans saut de niveau de titre

* Les textes en majuscule doivent être gérés avec `text-transform : uppercase;`
sous peine de voir les lecteurs d’écran prononcer les lettres une par une (T-E-X-T-E E-N…)
au lieu de l’énoncer normalement.

```html
  <h3>TEXTE EN MAJUSCULES INCORRECT</h3>
  <h3>Texte en majuscules correct</h3> (+ uppercase en CSS)
```

> Les sigles sont écris en majuscules mais sont balisés avec `abbr`.

* Les textes en majuscule doivent être gérés avec `text-transform : uppercase;`
sous peine de voir les lecteurs d’écran prononcer les lettres une par une (T-E-X-T-E E-N…)
au lieu de l’énoncer normalement.

```html
  <h3>TEXTE EN MAJUSCULES INCORRECT</h3>
  <h3>Texte en majuscules correct</h3> (+ uppercase en CSS)
```

### Autres recommandations

* La balise `<title>` est pertinente avec le contenu de la page.
* Les [[Images]] ont une alternative et les pictos sans texte ont un attribut title explicite.
* Chaque bloc de contenu est identifiable par une classe nommée relative à son contenu (Ex: Un bloc "Information de contact" devrait avoir une classe "contact"). _Un bloc ne doit pas être entouré uniquement de classes génériques de mise en page (grille) afin de pouvoir cibler un bloc particulier en vue de l'impression ou d'une modification ultérieure. _


> Les sigles sont écris en majuscules mais sont balisés avec `abbr`.

```html
<div class="col-md-6 col-sm-12"><!--Classes de mise en page-->
  <div class="contact"><!--Classe spécifique nommée par rapport au contenu-->
    [Contenu "Contact"]
  </div>
</div>
```

* Les liens vers des fichiers en téléchargement doivent être codés avec un title
reprenant l’intitulé, le format, le poids et l’indication de nouvelle fenêtre :

> Le mieux étant d'afficher ces informations dans l'intitulé du lien.

```html
<a href="#" title="Mon document - Format PDF, 42ko, nouvelle fenêtre" target="_blank">Mon document</a>
```

## Outils

* [[Intégration HTML avec Drupal]]
* [Validateur W3C](http://validator.w3.org/)
* [[Contrôle-de-qualité-HTML]]

## Outils pour tester l'accessibilité

* [Support des attributs ARIA par les lecteurs d'écran](http://blog.atalan.fr/support-des-attributs-aria-par-les-lecteurs-decran/)
* [Contrast Analyser](http://www.paciellogroup.com/resources/contrastAnalyser)
* Contrôler l'accessibilité du flash : [aDesigner](http://www.eclipse.org/actf/downloads/tools/aDesigner/)
* Extensions Firefox
 * [HTML validator](https://addons.mozilla.org/fr/firefox/addon/html-validator/)
 * [Wave toolbar](http://wave.webaim.org/toolbar/)
 * [Web developer](https://addons.mozilla.org/fr/firefox/addon/web-developer/)
* Extension Internet Explorer
 * [Web Accessibility Toolbar](http://www.paciellogroup.com/resources/wat/ie)
* Lecteur d'écran
 * [NVDA](http://www.nvda-fr.org/download.php)
 * [Jaws](http://www.freedomscientific.com/downloads/demo/FS-demo-downloads.asp)
 * [Voix 'Virginie'](http://dl.free.fr/getfile.pl?file=/MSqbyVaB/3-RSSolo4FrenchVirginie.exe)