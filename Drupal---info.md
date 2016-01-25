## Informations du thème

```
name = Institut Pasteur - RSE
description = Theme graphique pour le site Institut Pasteur RSE.
base theme = bootstrap
core = "7.x"
```

## Créer des régions

```
; ------------------------------------------------------------------------------
; Regions
; ------------------------------------------------------------------------------

regions[header]         = Entête
regions[highlighted]    = Mise en avant
regions[help]           = Aide
regions[content]        = Contenu
regions[sidebar_first]  = Barre latérale 1
regions[sidebar_second] = Barre latérale 2
regions[footer]         = Pied de page

regions_hidden[] = help
regions_hidden[] = highlighted
```

## Attacher des feuilles de styles

```
; ------------------------------------------------------------------------------
; CSS
; ------------------------------------------------------------------------------

stylesheets[all][] = assets/css/style.css

```

## Attacher des JavaScripts

```
; ------------------------------------------------------------------------------
; JavaScripts
; ------------------------------------------------------------------------------

; Librairies or plugins
scripts[] = assets/js/lib/modernizr.js
scripts[] = assets/js/plugins/jquery.equalize.js
scripts[] = assets/js/plugins/position.min.js

; App
scripts[] = assets/js/app.init.js
scripts[] = assets/js/app.ui.js
scripts[] = assets/js/app.responsive.js
scripts[] = assets/js/app.domready.js
```