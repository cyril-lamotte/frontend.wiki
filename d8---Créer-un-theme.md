## Pour commencer

1. Créer le dossier du _theme_ dans `themes/`
1. Créer un logo (_logo.svg_ par défaut)
1. Éditer `THEME.info.yml`
1. Créer un screenshot (screenshot.png 294x219) à la racine du thème.


## Logo PNG

Le logo par défaut est `logo.svg`, un fichier de config peut être créé pour [préciser un autre logo](https://www.drupal.org/node/2410787) 

> à faire **avant** l'installation du thème (ou désinstaller et réinstaller)

## Définir les `regions` dans `*.info.yml`

```yml
# Regions
regions:
  header: Header
  top_menu: Menu top
  breadcrumb: Breadcrumb
  content: Content
  sidebar_first: First sidebar
  sidebar_second: Second sidebar
  footer: Footer
```

> Les `regions` ne sont pas héritées du theme de base, si une seule est définie, il est nécessaire de toutes les définir.

