
## Sommaire

**Intégration :** [HTML](#html) | [CSS](#css) | [Composants UI](#composants-ui) | [Bug fixes / Polyfills](#bug-fixes--polyfills) | [[Conventions de codage]]

**Specs :** [[Fenêtres modales ou popin]]

**JavaScript :** [JavaScript](#javascript) | [jQuery](#jquery)

**Développement :** [Drupal](#drupal)

**Autre :** [[Commandes Linux]] | [Workflow](#workflow) | [Ergonomie](#ergonomie) | [[Photoshop]]

***

## HTML

> [[Guidelines HTML]] / :wheelchair: [[Guidelines Accessibilité]]

Domaine              | Documentations
---------------------|-------------------------------------------------------------------------
Docs                 | [[favicon]], [[iframe]], [[Templating email]], [[ARIA]], [[SVG]]
Formulaire           | [[Formulaires]], [[Champ numerique]]
Templates            | [Block](https://github.com/cyril-lamotte/frontend/blob/master/snippets/block.html), [Lexique A-Z](https://github.com/cyril-lamotte/frontend/blob/master/snippets/lexicon.html), [Media](https://github.com/cyril-lamotte/frontend/blob/master/snippets/block--media.html), [Toolbar](https://github.com/cyril-lamotte/frontend/blob/master/snippets/toolbar.html), [Breadcrumb](https://github.com/cyril-lamotte/frontend/blob/master/snippets/breadcrumb.html), [Image map](https://github.com/cyril-lamotte/frontend/blob/master/snippets/image-map-france.html), [Filtres](https://github.com/cyril-lamotte/frontend/blob/master/snippets/filters.html), [[Pagination]], [Google Maps Generator](https://coveloping.com/tools/google-maps-generator)
Graphiques          | [Image placehold.it](http://placehold.it/) ([ex](http://placehold.it/350x150/CCCCCC.png)), [Image Placekitten](http://placekitten.com/), [iconfinder](https://www.iconfinder.com)
Outils              | [Imagemap generator](http://imagemap-generator.dariodomi.de/)


## CSS

> [[Guidelines CSS]] / [[Guidelines Responsive Design]]

Domaine              | Documentations
---------------------|---------------
Préprocesseurs       | [[Guidelines SASS]], [[PostCSS]], [[Susy]], [[LESS]]
CSS3                 | [[rem]], [[CSS Animations]], [css3please](http://css3please.com/), [Éditeur de dégradé](http://www.colorzilla.com/gradient-editor/), [CSS Arrows](http://cssarrowplease.com), [box-shadow](https://coveloping.com/tools/css-box-shadow-generator), [[Box-sizing]], [HEX To RGB Converter](https://coveloping.com/tools/hex-rgb-converter), [[Links FX]], [[Effet de défilement sur iOS]]
Layout               | [Micro clearfix](http://nicolasgallagher.com/micro-clearfix-hack/)
Styles               | [[Image overlay]], [[Titres soulignés avec :after]], [[Curseur personnalisé]], [[Centrer verticalement]], [[Bulle]],  [[Flip]], [[Flexbox]], [[Overlay]], [[@font-face]], [[Checkbox & Radio CSS]], [[Text-overflow]]
Performances         | [[Data URI]]
Responsive Design    | [[Passer un tableau de mise en page sur 1 colonne]], [Plugin Responsive tables](https://github.com/filamentgroup/tablesaw), [Responsive Image Maps](https://github.com/stowball/jQuery-rwdImageMaps)
Outils               | [Aspect Ratio Calculator](https://coveloping.com/tools/aspect-ratio-calculator), [css2sass](http://css2sass.herokuapp.com/)



## JavaScript

> [[Guidelines JS]]

Domaine              | Documentations
---------------------|---------------
Scripts              | [[Récupérer les paramètres dans l'URL]], [Caractères spéciaux en octal](http://www.pjb.com.au/comp/diacritics.html), [[Tester l'existence d'une fonction ou variable]], [[Récupérer la sélection d'un select]], [[Déplacer le focus]], [selectAll](https://github.com/cyril-lamotte/frontend/tree/master/plugins/jquery.selectAll), [[Récupérer la hauteur du parent]], [[Print button]], [[RegExp - Chiffre dans une chaine]]
Qualité              | [JSdoc](http://usejsdoc.org)
Se passer de jQuery  | [[Vanilla JS]]

## Composants UI

Domaine              | Documentations
---------------------|---------------
Composants           | [[Ancres HTML]], [[Ancre haut de page]], [[Élément fixe]], [[Lien global]], [[Skip links]], [[Custom select]], [[Moving label]]



## jQuery

> Pro Tips [[jQuery]]

Domaine              | Documentations
---------------------|---------------
Tableaux             | [Table Sorter](https://github.com/Mottie/tablesorter), [[Tableau sortable]]
Scrollers            | [Custom scroller](http://manos.malihu.gr/jquery-custom-content-scroller), [scrollTo](https://github.com/flesler/jquery.scrollTo)
Formulaires          | [Autocomplétion avec jQuery UI](https://gist.github.com/cyril-lamotte/5480296), [[Plugin jQuery : Datepicker]], [Datepicker pour Bootstrap](http://www.malot.fr/bootstrap-datetimepicker/index.php)
Interactions         | [Kibo - Gestion du clavier](https://github.com/marquete/kibo), [Hammer.js - Gestion des 'gestures'](http://eightmedia.github.io/hammer.js/)
Navitation           | [Menu responsive](http://responsive-nav.com/)
Pops / Sliders       | [[Colorbox]], [[position()]], [[Flexslider]], [[Sliders]], [Pop panel](https://github.com/cyril-lamotte/frontend/tree/master/plugins/jquery.popPanel)



## Drupal

> Pro Tips [[Drupal]], [Liens d'administration utiles](Drupal---Admin)

Domaine              | Documentations
---------------------|---------------
Theming              | [Fichier info](Drupal---info), [Menu](Drupal---Menu), [Block](Drupal---Block), [Image](Drupal---Image), [Lien](Drupal---Lien), [Region](Drupal---Region), [[Templating]], [Page 404](Drupal---Page 404), [Meta](Drupal---Meta)
JavaScript           |[JavaScript](Drupal---JavaScript), [[JavaScript avec Drupal]]
Workflow             | [[Drush]], [[MySQL]], [[PostgreSQL]], [[Installer un site Drupal existant]]

### Étapes theming :

- Créer le theme (logo / screenshot / .info)
- S'assurer d'avoir une version récente de jQuery et pas d'erreur JS.
- Insérer les fonctions de template de base.
- Insérer les blocs dans les régions.
- Créer les features si nécessaire + les ajouter dans le master.


## Workflow

Domaine              | Documentations
---------------------|---------------
Projet               | [[Périmètre de test navigateurs]], [[Fichiers et arborescence]], [[Retours d'anomalie]], [[CV]]
Workflow             | [[Grunt]], [[Checklist]], [[Virtualhost]], [[Logiciels]], [emoji](http://www.emoji-cheat-sheet.com/), [[Versioning]], [[Git]]
Test                 | [[Inspecteur Web sur Android avec Google Chrome]], [[Inspecter sur iOS avec Safari]], [[Modifier l'UUID d'une MV VirtualBox]], [[Éditer le fichier hosts sous Mac]], [Lecteurs d'écrans : Commandes de bases](http://www.paciellogroup.com/blog/2015/01/basic-screen-reader-commands-for-accessibility-testing/)
Référencement        | [[Référencement : Règles de base]], [Google et microdonnées](https://support.google.com/webmasters/answer/99170?hl=fr), [Schémas de microdonnées](http://schema.org/docs/full.html)



## Bug fixes / Polyfills

Navigateur         | Documentations
-------------------|--------------------------------
Firefox            | [Supprimer l’espace intérieur des buttons ou input dans Firefox](http://codepen.io/cyril-lamotte/pen/LtjJI), [[Firefox ignore le max-width des images]]
iOS                | [[iOS Styles des champs]], [[Zoom sur les selects]]
Internet Explorer  | [IE10 : Masquer le 'clear-button'](http://msdn.microsoft.com/en-us/library/windows/apps/hh465740.aspx), [RGBa pour IE](http://kilianvalkhof.com/2010/css-xhtml/how-to-use-rgba-in-ie/), [[Placeholder]], [IE expand select width](http://powerkiki.github.io/ie_expand_select_width/), [IE9 : Limite de 4095 sélecteur par CSS](https://support.microsoft.com/fr-fr/kb/262161)



## Ergonomie

* [[Référentiel ergonomique d'un site mobile]]
* [[Navigation]]
* [[CRUD]]
* [[Carousel et alternatives]]
* [[Formulaire de contact]]
* [[Filtres]]