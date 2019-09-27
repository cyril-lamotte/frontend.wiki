
> Mettre de coté le code non-commité pour avoir un working directory propre.

```bash
git stash save "<description>" # Sauvegarder les modifications
git stash list                 # Lister les bouts de code (alias sl)
git stash show                 # Voir les fichiers
git stash apply                # Appliquer le code sur le working directory
git stash drop stash@{0}       # Supprimer un bout de code
```

