
## Afficher un grand titre sur fond de couleur

```shell
echoLabel () {
  printf "%40b" "\033[30;47;1m\n\n\n  $1\n\n\033[0m\n\n"
}
```

> [Gestion des styles](https://www.admin-linux.fr/bash-de-la-couleur-dans-le-shell/)