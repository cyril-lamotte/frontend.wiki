## Initialiser et lancer un projet

```
ng new <my-app> --style scss --skip-tests
cd <my-app>
ng serve --open
```



## Générer un composant / module / service

```bash
ng generate component Items --skip-tests
ng generate component Items/List --skip-tests # Sous-composant.

ng generate module questions --skip-tests

ng generate service questions/send --skip-tests

```

> Ajouter `--skip-tests` pour ne pas générer les fichiers .spec.ts

Pour afficher un composant, utiliser la balise relative au `selector` (ex: `<app-lost-password></app-lost-password>`)