## Ressources

* [[TypeScript]]
* [Angular API](https://angular.io/api)
* [Angular Materials](https://material.angular.io/components/categories)
* [Http Client tutorial](https://www.youtube.com/watch?v=_05v0mrNLh0)
* [RXjs](https://angular.io/guide/rx-library)
* [Primeng](https://www.primefaces.org/primeng/#/) Collection de composants UI


## Insérer du CSS/SCSS

> Modifier les extensions en `.scss` pour utiliser SASS.

Dans `angular.json`

```json
            "styles": [
              "src/scss/common.scss"
            ],
            "stylePreprocessorOptions": {
              "includePaths": [
                "src/scss",
                "src/scss/abstract/base",
                "src/scss/abstract/base/content"
              ]
            },
```

> `stylePreprocessorOptions['includePaths']` permet d'inclure des partials SASS sans spécifier le chemin complet.


## Toggle class

```html
<button type="button" [ngClass]="{'active': burgerOpen }" (click)="burgerOpen = !burgerOpen"></button>
```
