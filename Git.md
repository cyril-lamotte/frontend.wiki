## En savoir plus

* [Configuration](Configuration-git)
* [[Conventions de description des commits GIT]]
* [Branches](git-Branches)
* [Merge](Git-merge)
* [Rebase / Réécrire l'historique](Git-rebase)
* [Diff](Git-diff)


## Récupérer un projet

```bash
git clone [repo-url] [dossier]
```

## État du projet

```bash
git status                # alias st
git lg                    # Log
git remote update         # Récupère les références à jour (puis git stats -uno)
git remote get-url origin # Récupérer l'URL du projet
```

## Rechercher un commit

```bash
git lg --all --grep="<string>"
```

## Diff

```bash
git diff            # Modifications non stagées
git diff --staged   # Modifications stagées non committées
git diff HEAD       # Modifications par rapport au référentiel local
git difftool <file> # Voir le diff dans l'outil externe (alias dt)

# Comparer la version courante avec un sha1 d'un fichier.
git dt HEAD 12e54716e -- path/to/file
```

> -w : Ignorer les blancs.


## Ignorer des fichiers

> Créer un fichier à la racine : `.gitignore`

```
.DS_Store
.svn
node_modules/
```


## Add, commit & push

```bash
git add <files>         # git add . pour ajouter tous les fichiers.
git commit -m "Message" # alias ci
git pull --rebase       # alias pr, mettre à jour la version locale.
git push
```

```bash
git rebase --abort      # Annuler un rebase.
git commit --amend      # Modifier le commentaire du dernier commit
```

> [Changer le message d'un commit ancien (non push)](https://help.github.com/articles/changing-a-commit-message/)

```bash
git add --all && git commit -m "MAQ - Feeback" && git push # Add, commit & push en une ligne
```

## Annuler / récupérer

```bash
git reset                # Annuler les fichier ajouté dans l'index.
git reset HEAD <file>

git checkout .           # Annuler les changement fait sur la copie de travail.
git checkout 'master@{7 days ago}' -- path/to/file.txt # Récupérer une ancienne version.

git clean -f             # Supprimer les fichiers non-suivis (-fd pour les dossier).

git reflog               # Visualiser les modifications du HEAD (git reset --hard HEAD@{2} pour revenir à un état précédent)
```

## Cherrypick

> Aller chercher un commit précis sur une autre branche.

```bash
git cherry-pick cc600920d
```

## Tags

```bash
git tag                                 # Lister les tags
git tag -a 1.0.0 -m "tag version 1.0.0" # Créer un tag (local)
git push origin 1.0.0                   # Publier le tag
```

## Stash

> Mettre de coté le code non-commité pour avoir un working directory propre.

```bash
git stash save "<description>" # Sauvegarder les modifications
git stash list                 # Lister les bouts de code (alias sl)
git stash show                 # Voir les fichiers
git stash apply                # Appliquer le code sur le working directory
git stash drop stash@{0}       # Supprimer un bout de code
```

