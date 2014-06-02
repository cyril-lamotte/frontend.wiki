Afin de cibler des styles CSS pour _Internet Explorer_, utiliser la syntaxe suivante autour de la balise `html` (Exemple : [layout.html](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/layout.html)):

```html
<!--[if lte IE 7]><html lang="fr" class="ie7 lte-ie8"><![endif]-->
<!--[if IE 8]><html lang="fr" class="ie8 lte-ie8"><![endif]-->
<!--[if IE 9]><html lang="fr" class="ie9"><![endif]-->
<!--[if gt IE 9]><!--><html lang="fr"><!--<![endif]-->
```

Ainsi, en CSS, écrire la ligne “standard”, puis les lignes spécifiques à IE :

```css
.test { color: #000; }
.ie7 .test { zoom: 1; }
```

## Attention

* Limiter le plus possible l'utilisation de ces styles spécifiques pour optimiser la maintenance.
* Éviter d'utiliser des hacks CSS (ex : « _margin : » ou « html * » etc.).
* Éviter d'utiliser des polyfills quand l'unique but est de simplifier le développement (ex : selectivizr, prefix-free). _Les utilisateurs d'IE ont suffisamment de lenteurs pour ne pas les surcharger de scripts_
