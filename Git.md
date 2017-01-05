
> [Configuration](Configuration git)

# Commandes de base

```
git clone [repo-url] [dossier]
```

## État du projet

```bash
git status # (alias st)
git lg # Log
git add # (`git add .` pour ajouter tous les fichiers)
git diff origin/master # Voir les différences avec origin/master
```


## Add

```
git add <files>
```

> `git add .` pour ajouter tous les fichiers


## Commit & push

```
git commit -m "Message"
git push
```

```
git commit --amend # Modifier le commentaire du dernier commit
```


> alias `ci`


## Annuler un `git add`

```
git reset HEAD <file>
```

## Récupérer une ancienne version

```shell
git checkout 'master@{7 days ago}' -- path/to/file.txt
```

## Tags

```
# Lister les tags
git tag

# Créer un tag (local)
git tag -a 1.0.0 -m "tag version 1.0.0"

# Publier le tag
git push origin 1.0.0
```

## Ignorer des fichiers

> Créer un fichier à la racine : `.gitignore`

```
.DS_Store
.svn
node_modules/
```
