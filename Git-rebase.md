
## Rebaser

1. Sur la branche `my-feature`, faire `git rebase develop`

2. Résoudre les conflits si nécessaire.

3. Aller sur la branche `develop`, puis `git rebase my-feature`

***

## Squash : réunir plusieurs commit en 1

:warning: Ne pas squasher des commits déjà pushé.

a/ Récupérer le sha1 du commit précédent (dernier commit qu'on ne veut pas modifier).

```bash
git log
```

![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/git/git-rebase-1-log.png)

b/ Lancer le rebase interactif

```bash
git rebase -i <sha1>
```

Puis remplacer `pick` par `squash` sauf pour la 1ère ligne pour fusionner les commits.

![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/git/git-rebase-2-squash.png)

c/ Éditer le nouveau message de commit

![](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/git/git-rebase-3-commit.png)


