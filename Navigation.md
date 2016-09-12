
* Les liens de niveau 1 pointent-ils vers une page ?

Si oui, le clic sur ces liens ne pourront pas permettre d'ouvrir un sous-menu (le clic redirigera alors vers la cible du lien). Le sous-menu devra s'ouvrir au survol/focus.

> **Warning** Le survol n'existant pas en tactile. La navigation doit être adaptée.

**Solution 1 :** Créer des boutons "flèche" supplémentaires à coté de chaque lien "père" permettant de déplier le sous-menu :

```
Rubrique 1  | - |
  Sous-rubrique 1
  Sous-rubrique 2
Rubrique 2  | > |
Rubrique 3  | > |
```

**Pour :**
* Les rubriques de niveau 1 sont accessibles en 1 clic.

**Contre :**
* N'est pas intuitif sur mobile, de manière générale, une ligne est cliquable sur sa totalité.
* L'espace étant limité sur mobile, le bouton sera petit et donc difficile d'accès.
* L'utilisateur risque facilement de passer à coté de la possibilité d'ouvrir le menu.

**Conclusion :**

Ergonomie :-1: 

***

**Solution 2 :** Une lien de sous-menu est dynamiquement ajouté dans la rubrique :

```
Rubrique 1  | - |
  Rubrique 1
  Sous-rubrique 1
  Sous-rubrique 2
Rubrique 2  | > |
Rubrique 3  | > |
```


**Pour :**
* Intuitif, pas de question à se poser, 1 clic déplie le menu, un 2ème clic pour accéder à la rubrique ou à un sous-menu.
* On exploite tout l'espace du mobile pour 1 fonction, c'est plus clair.

**Contre :**
* Les rubriques de niveau 1 sont accessibles en 2 clics.

**Conclusion :**

Ergonomie :+1: 


## Menu sticky

:+1:  Menu ou fonctions accessibles rapidement
:-1:  Une partie du contenu est masquée

Si un menu sticky doit être utilisé, il doit être le plus réduit possible pour laisser place au contenu.
