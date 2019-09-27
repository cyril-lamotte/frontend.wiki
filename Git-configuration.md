## Configuration

```bash
git config --global --list         # Afficher la configuration.

git config --global -e             # Editer la configuration.
git config core.filemode false     # Ne pas remonter les différence de droits.
git config core.autocrlf true      # Ne pas remonter les différence de fin de ligne.
```


## Paramétrer l'éditeur de texte

```
[core]
  editor = \"C:\\Users\\clamotte\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe\" --wait
```

## Éviter les warnings pour les caractères de fin de ligne.

```
[core]
  autocrlf = true
  safecrlf = false
```

## Alias

```
[alias]
  ci   = commit
  cim  = commit -m
  cia  = commit -a -m
  ciam = commit --amend
  st   = status
  co   = checkout
  pr   = pull --rebase
  br   = branch
  sl   = stash list
  sld  = stash list --date=local
  sa   = stash apply
  ss   = stash save --include-untracked
  lg   = log --graph --pretty=tformat:'%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%an %ar)%Creset'
  dt   = difftool
```

## Paramétrer l'outil de merge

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
