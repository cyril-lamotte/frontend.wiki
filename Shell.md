
## Variables

```sh
label_ok="\033[32m[ok]\033[0m";
label_error="\033[31m[error]\033[0m";
```

## Condition (if)

```sh
# If
if [ -d "$variable" ]; then
  printf "Suppression de $variable"
  printf "%50b\n" $label_ok
fi
```


## Afficher un grand titre sur fond de couleur

```shell
echoLabel () {
  printf "%40b" "\033[30;47;1m\n\n\n  $1\n\n\033[0m\n\n"
}

echoLabel "Title"

```

![Show big title](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/shell__title.png)

> [Gestion des styles](https://www.admin-linux.fr/bash-de-la-couleur-dans-le-shell/)