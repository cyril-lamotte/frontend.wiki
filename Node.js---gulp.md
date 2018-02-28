## Installation d'un environnement `nodejs / gulp`

* [nodejs](https://nodejs.org/en/)
* `gulp` installé en global `npm install --global gulp`
* `npm` (mise à jour: `npm install -g npm`)

```js
// Installation de packages.
npm install package-name
```

> `--save-dev` ou `-D` : Ajouter dans la liste des dépendances

```js
// Mettre à jour le package.json.
npm install -g npm-check-updates
ncu  --packageFile package.json
ncu  --packageFile package.json -u
npm update
```


## Gulp

```js
// Lancer la tâche gulp par défaut.
gulp
```

## En cas de problème

```bach
npm outdated # Vérifier si des packages sont dépassés
npm list --depth=0 # Obtenir la version des packages
npm cache clean --force # Vider le cache
```

### Générer des sprites

* https://github.com/twolfson/gulp.spritesmith


## Nouveau projet gulp

```
npm init // Générer package.json
npm install gulp -D
touch gulpfile.js
gulp --help
```

## Gulpfile

[[Gulpfile]]
