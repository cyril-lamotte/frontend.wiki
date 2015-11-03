
## Créer des régions

```
; ------------------------------------------------------------------------------
; Regions
; ------------------------------------------------------------------------------

regions[navigation]     = 'Navigation'
regions[header]         = 'Entête'
regions[content]        = 'Contenu'
regions[sidebar_first]  = 'Barre latérale'
regions[sidebar_second] = 'Sous-contenu'
regions[footer]         = 'Pied de page'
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