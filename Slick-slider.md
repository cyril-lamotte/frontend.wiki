
http://kenwheeler.github.io/slick/

## Slick & flex

Si le slider est enfant d'un élément flex, il peut s'agrandir anormalement.
Ajouter ```min-width: 0;``` sur le flex-item parent.

> The solution is to add min-width: 0px; on the flex children and their expansion will be restricted to the overall layout. 