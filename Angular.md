## Initialiser et lancer un projet

```
ng new <my-app>
cd my-app
ng serve --open
```

## Ressources

* [[TypeScript]]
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

## Masquer une zone

```html
<div *ngIf="edit"></div>
```

```ts
public edit = false;
```