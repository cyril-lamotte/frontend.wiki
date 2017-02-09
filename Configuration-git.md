## Configuration

```shell
git config --get remote.origin.url # Obtenir l'url source.
git config --global -e # Editer la configuration.
```


## Modifier l'éditeur de texte

```
[core]
  editor = \"D:/Sublime Text 3/sublime_text.exe\" --multiinstance
```

## Alias

```
[alias]
  ci = commit
  st = status
  co = checkout
  pr = pull --rebase
  lg = log --graph --pretty=tformat:'%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%an %ar)%Creset'
```

## Modifier l'outil de merge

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

## Ne pas remonter les différence de droits

```
git config core.filemode false
```
