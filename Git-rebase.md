:warning: Ne pas rebaser des commits déjà pushé.

1. Squash (:fr: écraser) : réunir plusieurs commit en 1

a/ 

```bash
git log  # Récupérer le sha1 du commit précédent (dernier commit qu'on ne veut pas modifier).
```

![](https://github.com/cyril-lamotte/frontend/blob/master/wiki/git/git-rebase-1-log.png?raw=true)

```bash
git rebase -i <sha1>  # Lancer le rebase interactif
```

<Mettre des images>