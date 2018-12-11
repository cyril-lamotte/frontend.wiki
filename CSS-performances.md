
## Ne pas utiliser @import

`@import` empêche la parallélisation du chargement des CSS.

## Utiliser les CSS "critiques"

Les CSS pour les éléments présents au dessus de la ligne de flottaison sont "inlinés" dans une balise `<style>`.

## Media Queries

```
<link rel="stylesheet" href="small.css" media="(min-width: 20em)" />
```

Les CSS `media="all"` et celles correspondant à l'affichage actuel ont une haute priorité et bloquent le rendu.
Décomposer les CSS selon les tailles d'écran permet de les dé-prioriser.

## Ne pas placer `<link rel="stylesheet" />` avant les scripts.

```
<link rel="stylesheet" />
<script>Console.log(I will not run until slow-loading-stylesheet.css is downloaded.)</script>
```

> Note : il ne faut pas que le script dépende de CSS, car il n'est pas encore chargé.

> Source : [csswizardry.com](https://csswizardry.com/2018/11/css-and-network-performance/)

