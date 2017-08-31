## Installation d'un environnement `nodejs / gulp`

* [nodejs](https://nodejs.org/en/)
* `gulp` installé en global `npm install --global gulp`
* `npm` > 3 (mise à jour: `npm install -g npm`)


```js
// Installation de packages
npm install package-name
```

> --save-dev : Ajouter dans la liste des dépendances (`gulpfile.js`)


```js
// Vérifier si des packages sont dépassés
npm outdated
```



## Gulp

```js
// Lancer la tâche gulp par défaut.
gulp
```

## En cas de problème

```js
npm cache clean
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

> -D = --save-dev

## Gulpfile

[[Gulpfile]]
