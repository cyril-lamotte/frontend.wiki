## Ressources

- [Documentation sur git-scm.com](https://git-scm.com/book/fr/v1/D%C3%A9marrage-rapide)
- [gitsheet](https://gitsheet.wtf/)

## En savoir plus

* [Configuration](Configuration-git)
* [[Conventions de description des commits GIT]]
* [Branches](git-Branches)
* [Merge](Git-merge)
* [Rebase / Réécrire l'historique](Git-rebase)
* [[Git flow]]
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
git remote -v             # Obtenir le nom du dépôt distant et son URL.
```

## Rechercher

### Rechercher un commit

```bash
git lg --all --grep="<string>" # Rechercher dans les commmits.
git log --follow -- <filename> # Liste les commits de ce fichier.
git log -p <file>              # Visualiser les modifications d'un fichier.
```

### Rechercher une chaine

```git
git grep <string>
```

## Add, commit & push

```bash
git add <files>         # git add . pour ajouter tous les fichiers.
git commit -m "Message" # alias ci
git pull --rebase       # alias pr, mettre à jour la version locale.
git push
```

```bash
git add --all && git commit -m "MAQ - Feeback" && git push # Add, commit & push en une ligne
```

```bash
git rebase --abort      # Annuler un rebase.
git commit --amend      # Modifier le commentaire du dernier commit
```

> [Changer le message d'un commit ancien (non push)](https://help.github.com/articles/changing-a-commit-message/)


## Annuler / récupérer

```bash
git reset                # Annuler les fichier ajouté dans l'index.
git reset HEAD <file>
git reset --hard         # Annuler les modifications.

git checkout .           # Annuler les changement fait sur la copie de travail.
git checkout 'master@{7 days ago}' -- path/to/file.txt # Récupérer une ancienne version.

git clean -f             # Supprimer les fichiers non-suivis (-fd pour les dossier).

git reflog -50           # Visualiser les modifications du HEAD (git reset --hard HEAD@{2} pour revenir à un état précédent).
git reflog --pretty='%h %Cred%cD%Creset %gd %gn %Cgreen%gs%Creset -50' # Pretty
```

## Cherry-pick

> Aller chercher un commit précis sur une autre branche.

```bash
git cherry-pick cc600920d
```

