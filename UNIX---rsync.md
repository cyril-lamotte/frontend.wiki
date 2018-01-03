
```unix
rsync -av --exclude 'path/to/excludedfolder' /path/to/source/ /path/to/destination/
```

> Le "/" final à la fin de la source est important (il évite de générer un dossier 'source' dans 'destination')

Paramètres   | Détails
-------------|-----------------------------------------------------
-a           | Archive -- Conserve les droits des fichiers
-v           | Verbose -- Affiche les détails de l'opération
--exclude    | Pour exclure un dossier -- Est relatif à la source

Exemple :

```unix
rsync -av --exclude '.git*' --exclude 'node_modules*' /project/source/ /project/destination/
```