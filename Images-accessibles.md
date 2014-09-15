## Alt, title et longdesc, des rôles différents

### Title

L'attribut `title` affiche une infobulle au passage de la souris.
Il peut être lu par les lecteurs d'écran.

Le `title` d'un lien doit apporter plus d'information que son intitulé (Contenu de la balise).
L'attribut `title` sur la balise `img` est rarement utilisé, il est pertinent dans le cas de pictogramme où  sa fonction est alors affiché.

Exemples :

```html
<a href="..." title="En savoir plus sur [titre de l'article]">En savoir plus</a>
<a href="..."><img title="Imprimer" alt="Imprimer" /></a>
```

### Alt

C'est l'équivalent textuel de l'image.
L'attribut `alt` permet d'afficher un texte de remplacement quand l'image associée n'est pas téléchargée.  En condition normale, l'attribut n'est jamais affiché.
Il doit reprendre exactement le texte intégré dans l'image s'il existe. Une image de décoration doit voir son attribut `alt` vide (`alt=""`).
Il n'y a pas de vrai limite "légale" à la longueur du contenu de l'attribut `alt`. Si le contenu du `alt` nécessite une structuration (ex: titre + p), il faut alors préférer l'attribut `longdesc` ou une alternative directement dans la page.

### Longdesc

Certains lecteurs d'écran proposent d'appuyer sur entrée pour aller lire cette longue description. Sa valeur est une URL (un fichier html). Cet attribut est peu implémenté par les navigateurs, on recommande généralement de mettre le contenu en texte classique dans la même page, alors, l'image peut-être considérée comme "de décoration".

```html
<img [...] longdesc="description.html">
```