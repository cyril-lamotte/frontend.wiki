
Les mobiles ayant une densité de pixels supérieure (x2 ou plus), les images de définition x1 paraissent un peu floues.
Pour avoir une image nette il faut produire une image ayant au minimum 4 fois plus de pixel.

Ex: Une image 100x50 devrait être modifiée en 200x100 pour être nette sur un mobile haute résolution. 

Ensuite, techniquement, l'image de 200px doit être affichée sur 100px (ex : via un `<img src="mon-image-200px.jpg" [...] width="100">` ou via CSS selon les contextes).

> :warning: Une image avec 4 fois plus de pixels à un impact sur les performances.

## Recommandation

N'utiliser les images HD que pour les visuels très importants pour l'utilisateur.