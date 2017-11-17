## Ressources

* [Primeng](https://www.primefaces.org/primeng/#/) Collection de composants UI


## Toggle class

```html
<button type="button" [ngClass]="{'active': burgerOpen }" (click)="burgerOpen = !burgerOpen"></button>
```

```ts
// Variable à déclarer.
public burgerOpen: boolean = false;
```