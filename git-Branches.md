# Branches

```bash
# Lister des branches (`-r` pour remote).
git branch

# Création d'une branche à partir de la révision courante ou d'un commit.
git branch <nom_branche>
git branch branchname <sha1-of-commit>
git checkout -b <nom_branche> # Créer et accéder à la nouvelle branche.
git checkout -b <local-branch-name> origin/<remote-branch-name> # Créer une version locale d'une branche distante.


# Changer la branche active (`-` : switcher avec la branche précédente).
git checkout <nom_branche>
git co -

# Renommer une branche locale.
git branch -m <ancien_nom> <nouveau_nom>

# Supprimer la branche locale.
git branch -d <nom_branche> 

# Supprimer la branche distante.
git push origin --delete <nom_branche>

# Pusher une branche.
git push origin <nom_branche>
```

## Merge

```ssh
git checkout <nom_branche_à_maj>
git merge <nom_branche_fix>
```

## Rebaser une branche

Prérequis : La branche master est up-to-date avec `git pr`.

### Réintégrer les changements de master.

```ssh
git co <branche>
git rebase master
```