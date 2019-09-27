## Installation d'un environnement `nodejs / gulp`

* [nodejs](https://nodejs.org/en/)
* `gulp` installé en global `npm install --global gulp`
* `npm` (mise à jour: `npm install -g npm`)

```bash
# Installation d'un package.
npm install package-name
```

> `--save-dev` ou `-D` : Ajouter dans la liste des dépendances

```bash
# Mettre à jour le package.json.
npm install -g npm-check-updates
ncu  --packageFile package.json
ncu  --packageFile package.json -u
npm install
```


## Gulp

```js
// Lancer la tâche gulp par défaut.
gulp
```

## En cas de problème

```bash
npm outdated            # Vérifier si des packages sont dépassés
npm list --depth=0      # Obtenir la version des packages
npm cache clean --force # Vider le cache
```

## Nouveau projet gulp

```bash
npm init # Générer package.json
npm install gulp -D
touch gulpfile.js
gulp --help
```

## Gulpfile

[[Gulpfile]]

* https://github.com/twolfson/gulp.spritesmith
