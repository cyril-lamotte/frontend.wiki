
```bash
git status
```

> Répérer la section "Unmerged paths".

```bash
git mergetool
```

## To accept remote/other version. This will reject any local changes you did for that file

```bash
git checkout --theirs path/file. .
```

## To accept local/our version, use:

```bash
git checkout --ours path/file
```