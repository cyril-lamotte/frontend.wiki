## Définir le chemin des CSS

`angular.json`

```json
"styles": [
  "src/assets/scss/styles.scss"
],
```

## Créer des alias

> Dans `tsconfig.json`, créer des alias pour simplifier l'import des composants.

```json
  "compilerOptions": {
    "baseUrl": "src",
    "paths": {
      "@app/*": ["app/*"],
      "@items/*": ["app/items/*"]
    }
  }
```

```ts
import { ItemListComponent } from '@items/item-list/item-list.component';
```