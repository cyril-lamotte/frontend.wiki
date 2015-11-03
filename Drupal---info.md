
## Créer des régions

```
; ------------------------------------------------------------------------------
; Regions
; ------------------------------------------------------------------------------

regions[page_top]       = haut de page
regions[header]         = Entête
regions[highlighted]    = Mise en avant
regions[help]           = Aide
regions[content]        = Contenu
regions[sidebar_first]  = Barre latérale 1
regions[sidebar_second] = Barre latérale 2
regions[footer]         = Pied de page
regions[page_bottom]    = Bas de page

regions_hidden[] = help
regions_hidden[] = highlighted
```

## Attacher des feuilles de styles

```
; ------------------------------------------------------------------------------
; CSS
; ------------------------------------------------------------------------------

stylesheets[all][] = assets/css/style.css

; Exclude CSS
;exclude[css][] = 'modules/menu/menu.css'
```

## Attacher des JavaScripts

```
; ------------------------------------------------------------------------------
; JavaScripts
; ------------------------------------------------------------------------------

scripts[] = assets/js/lib/modernizr.js
scripts[] = assets/js/plugins/jquery.equalize.js
scripts[] = assets/js/plugins/position.min.js
scripts[] = assets/js/app.js
scripts[] = assets/js/app.ui.js
scripts[] = assets/js/app.ui.home.js
scripts[] = assets/js/app.domready.js
```