
## Route actuelle

```ts
this.router.url !== '/login'
```

## Template, rendre actif le lien courant

```html
<a routerLink="/list" routerLinkActive="active">List</a>
```

## Créer les routes

```ts
import { RouterModule, Routes } from '@angular/router';
```

```ts
// Create routes.
const appRoutes: Routes = [
  {
    path: 'list',
    component: ListComponent,
    data: { title: 'List page' }
  },
  {
    path: 'home',
    component: HomeComponent,
    data: { title: 'Home page' }
  },
  {
    path: '',
    redirectTo: '/home',
    pathMatch: 'full'
  },
  { path: '**', component: PageNotFoundComponent }
];

@NgModule({
  imports: [
    RouterModule.forRoot(
      appRoutes,
      { enableTracing: false } // <-- debugging purposes only
    )
  ],
})
```

