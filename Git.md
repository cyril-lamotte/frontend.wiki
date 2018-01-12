## Configuration

* [Configuration](Configuration-git)
* [[Conventions de description des commits GIT]]

## Commandes

* [Branches](git-Branches)
* [Merge](Git-merge)


## Récupérer un projet

```
git clone [repo-url] [dossier]
```

## État du projet

```bash
git status # alias st
git lg # Log
git remote update # Récupère les références à jour (puis git stats -uno)
```

## Diff

```bash
git diff # Modifications non stagées
git diff --staged # Modifications stagées non committées
git diff HEAD # Modifications par rapport au référentiel local
```

> -w : Ignorer les blancs.

## Branches

```bash
# Lister des branches (`-r` pour remote).
git branch

# Création d'une branche à partir de la révision courante ou d'un commit.
git branch <nom_branche>
git branch branchname <sha1-of-commit>

# Changer la branche active (`-` : switcher avec la branche précédente).
git checkout <nom_branche>
git co -

# Supprimer la branche locale.
git branch -d the_local_branch 
```


## Ignorer des fichiers

> Créer un fichier à la racine : `.gitignore`

```
.DS_Store
.svn
node_modules/
```


## Add, commit & push

```bash
git add <files> # git add . pour ajouter tous les fichiers.
git commit -m "Message" # alias ci
git pull --rebase # alias pr, mettre à jour la version locale.
git push
```

```
git rebase --abort # Annuler un rebase.
```

```
git commit --amend # Modifier le commentaire du dernier commit
```

> [Changer le message d'un commit ancien (non push)](https://help.github.com/articles/changing-a-commit-message/)

```
git add --all && git commit -m "MAQ - Feeback RSI" && git push # Add, commit & push en une ligne
```

## Annuler / récupérer

```bash
git reset # Annuler les fichier ajouté dans l'index.
git reset HEAD <file>

git checkout . # Annuler les changement fait sur la copie de travail.
git checkout 'master@{7 days ago}' -- path/to/file.txt # Récupérer une ancienne version.

git clean -f # Supprimer les fichiers non-suivis (-fd pour les dossier).
```

## Tags

```bash
git tag # Lister les tags
git tag -a 1.0.0 -m "tag version 1.0.0" # Créer un tag (local)
git push origin 1.0.0 # Publier le tag
```

