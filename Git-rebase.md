:warning: Ne pas rebaser des commits déjà pushé.

1. Squash (:fr: écraser) (réunir plusieurs commit en 1)

```bash
git lg                # 1. Récupérer le sha1 du commit précédent (dernier commit qu'on ne veut pas modifier).
git rebase -i <sha1>  # Lancer le rebase interactif
```

<Mettre des images>