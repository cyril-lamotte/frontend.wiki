## Navigation

Commande   | Description
-----------|-----------------------------------
`history`  | Voir l'historique des dernières commandes
`!175`     | Executer la commande n°175 dans l'historique
`pwd`      | Affiche le dossier courant (print working directory)


## Éditer un fichier

Commande | Description
---------|-----------------------------------
vi       | Lancer l'éditeur de fichier.
i        | Passer en mode Insertion.
ECHAP    | Quitter le mode insertion.
dd       | Supprimer une ligne
:w       | Sauvegarder les modifications.
:q       | Quitter l'éditeur.
:q!      | Forcer à quitter sans sauvegarder.

## Executer un fichier sql
```
system("mysql -u root -p pass mabase< c:/mabase.sql")
```

## Changer les droits de fichiers en masse
```
find . -type f -exec chmod 664 {} \;
```

## Changer les droits de répertoires en masse
```
find . -type d -exec chmod 775 {} \;
```

## .tar des fichiers modifiés lors des dernières 24h
```
tar cvf xxx.tar `find ./ -type f -mtime -1 -print`
```