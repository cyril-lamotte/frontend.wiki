## Installation d'un environnement `nodejs / gulp`

* [nodejs](https://nodejs.org/en/)
* `gulp` installé en global `npm install --global gulp`
* `npm` > 3 (mise à jour: `npm install -g npm`)


### Installation de packages

```js
npm install package-name
```

> --save-dev : Ajouter dans la liste des dépendances (`gulpfile.js`)


```js
// Vérifier si des packages sont dépassés
npm outdated
```



## Gulp

> Lancer la tâche par défaut

```js
gulp
```

### Générer des sprites

* https://github.com/twolfson/gulp.spritesmith
