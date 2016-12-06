## Informations du thème

```
name = Nom du thème
description = Description du thème
package = Core
version = 1.0
core = "7.x"
```

## Définir les régions

```
; ------------------------------------------------------------------------------
; Regions
; ------------------------------------------------------------------------------

regions[header]         = Entête
regions[navigation]     = Navigation
regions[highlighted]    = Mise en avant
regions[help]           = Aide
regions[content]        = Contenu principal
regions[sidebar_first]  = Barre latérale 1
regions[sidebar_second] = Barre latérale 2
regions[footer]         = Pied de page


; These regions are not visible.

regions[page_top]       = Page top
regions[page_bottom]    = Page bottom


; These regions are not visible in blocks configuration page.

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
scripts[] = assets/js/plugins/contrib/position.min.js
scripts[] = assets/js/plugins/custom/jquery.equalize.js

; App
scripts[] = assets/js/app.js
scripts[] = assets/js/app.ui.js
```