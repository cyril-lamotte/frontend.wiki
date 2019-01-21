## Initialiser et lancer un projet

```
ng new <my-app>
cd my-app
ng serve --open
```

## Ressources

* [[TypeScript]]
* [Primeng](https://www.primefaces.org/primeng/#/) Collection de composants UI


## Toggle class

```html
<button type="button" [ngClass]="{'active': burgerOpen }" (click)="burgerOpen = !burgerOpen"></button>
```

```ts
// Variable à déclarer.
public burgerOpen: boolean = false;
```

## Masquer une zone

```html
<div *ngIf="edit"></div>
```

```ts
public edit = false;
```