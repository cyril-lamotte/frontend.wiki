
(Configuration)[Configuration git]

# Config

### Modifier l'éditeur de texte

```
git config --global -e
```

```
[core]
  editor = \"D:/Sublime Text 3/sublime_text.exe\" --multiinstance
```

```
[mergetool]
    prompt = false
    keepBackup = false
    keepTemporaries = false

[merge]
    tool = winmerge

[mergetool "winmerge"]
    name = WinMerge
    trustExitCode = true
    cmd = "/c/Program\\ Files\\ \\(x86\\)/WinMerge/WinMergeU.exe" -u -e -dl \"Local\" -dr \"Remote\" $LOCAL $REMOTE $MERGED

[diff]
    tool = winmerge

[difftool "winmerge"]
    name = WinMerge
    trustExitCode = true
    cmd = "/c/Program\\ Files\\ \\(x86\\)/WinMerge/WinMergeU.exe" -u -e $LOCAL $REMOTE
```


# Commandes de base

```
git status
git add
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
git tag -a 1.0.0 -m "tag version 1.0.0"

# Publier le tag
git push origin 1.0.0
```


## Ignorer des fichiers

> Créer un fichier à la racine : `.gitignore`

```
.DS_Store
.sass-cache
.svn
node_modules/
```
