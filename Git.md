## Config

### Modifier l'éditeur de texte

```
git config --global -e
```

```
[core]
  editor = \"D:/Sublime Text 3/sublime_text.exe\" --multiinstance
```

## Commandes de base

```
git status
```

## Commit

```
git commit -m "Message"
```

## Annuler un `git add`

```
git reset HEAD <file>
```

## Tags

```
# Lister les tags
git tag

# Créer un tag (local)
git tag -a v1.0.0 -m "tag version 1.0.0"

# Publier le tag
git push origin v1.0.0
```


## Ignorer des fichiers

> Créer un fichier à la racine : `.gitignore`

```
.DS_Store
.sass-cache
.svn
node_modules/
```