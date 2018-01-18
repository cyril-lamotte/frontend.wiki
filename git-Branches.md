# Branches

```bash
# Lister des branches (`-r` pour remote).
git branch

# Création d'une branche à partir de la révision courante ou d'un commit.
git branch <nom_branche>
git branch branchname <sha1-of-commit>
git checkout -b <nom_branche> # Créer et accéder à la nouvelle branche.

# Changer la branche active (`-` : switcher avec la branche précédente).
git checkout <nom_branche>
git co -

# Supprimer la branche locale.
git branch -d the_local_branch 

# Supprimer la branche distante.
git push origin --delete the_remote_branch

# Pusher une branche.
git push origin nom-de-la-branche
```