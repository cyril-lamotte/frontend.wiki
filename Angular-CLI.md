## Initialiser et lancer un projet

```
ng new <my-app> --style scss
cd <my-app>
ng serve --open
```

## Générer un composant

```
ng generate component Items --skip-tests
ng generate component Items/List --skip-tests // Sous-composant
```

> Ajouter `--skip-tests` pour ne pas générer les fichiers .spec.ts

Pour afficher un composant, utiliser la balise relative au `selector` (ex: `<app-lost-password></app-lost-password>`)