## Un style est à appliquer sur un élément

1/ Vérifier dans le styleguide que le style n'est pas déjà existant. Si oui, passer au 3/
2/ Si non, créer une mixin + une classe générique du même nom + l'insérer dans le styleguide
3/ Si l'HTML est éditable, utiliser la classe générique, sinon utiliser le contexte pour appliquer la mixin.

Utiliser les classes réduira le poids du fichier CSS. (Les mixins ne font que dupliquer le code)