L'idée est d'avoir des données objectives pour comparer deux versions.

## Préparation de Drupal (le cas échéant)

- Activer les compression CSS et JS (Désactiver les settings de dev)
- Vider les caches drupal
- Se déconnecter de drupal
- Afficher une première fois la page pour éviter tous les calculs de cache de drupal.


## Panneau Network de Chrome

- Mode responsive mobile iPhone 5/SE
- Option Capture screenshots cochée
- Option Disable cache cochée
- Option Show overview cochée
- Option connexion sur Fast 3G


## Lancement de l'analyse

- `CTRL+F5` pour lancer l'analyse
- Exporter en har
- Faire un screenshot de l'écran
- Faire 3 fois l'analyse pour être certain de la cohérence des données, relever les valeurs :
DOM content loaded, Load, Temps pour première image

