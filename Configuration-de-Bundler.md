> :warning: OBSOLETE, ce n'est plus utilisé.

`Bundler` permet d'exécuter des version de gem différentes pour chaque projet.

## Gemfile

Le Gemfile est le fichier qui référence les versions des gems pour un projet. Utiliser `bundler init` pour le générer.
[Exemple de Gemfile](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/Gemfile)

## Installer les gems

> Plusieurs versions de gem peuvent cohabiter

```
bundler install
```

> Un fichier Gemfile.lock sera créé, *ne pas le supprimer*

```
bundler update
```

## Lancer la bonne version de compass

```
bundler exec compass watch
```