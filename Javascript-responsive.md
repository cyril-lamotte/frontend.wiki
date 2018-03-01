
> Nous devons gérer les changement de taille de fenêtre ou les basculement portrait/paysage.

Ex: Un script est appliqué sur un éléments visible à la fois sur petits et grands écrans, mais génère un rendu différent selon les écrans. On souhaite qu'en changeant de taille d'écran, le script s'adapte et applique l'apparence adaptée.

## Option 1 : Un HTML différent (juste un masquage CSS)

L'HTML est dupliqué et on masque l'un ou l'autre via `CSS/@media`.

:warning: Moins bonne performances, on fait télécharger plus de contenu que nécessaire.


## Option 2 : Détection

Le script applique le bon affichage et désactive le précédent.

:warning: Les scripts doivent avoir une fonction "destroy" pour revenir à l'état initial. Il faut revenir à l'état "sans javascript" pour appliquer l'autre version.




## Performances

Écouter l'évènement `resize` peut-être coûteux en performance. Le plugin [jquery-throttle-debounce](https://github.com/cowboy/jquery-throttle-debounce) permet de vérifier 1 fois tous les "x".








