```bash
git diff            # Modifications non stagées
git diff --staged   # Modifications stagées non committées
git diff HEAD       # Modifications par rapport au référentiel local
git difftool <file> # Voir le diff dans l'outil externe (alias dt)

# Comparer la version courante avec un sha1 d'un fichier.
git dt HEAD 12e54716e -- path/to/file
```

> -w : Ignorer les blancs.
