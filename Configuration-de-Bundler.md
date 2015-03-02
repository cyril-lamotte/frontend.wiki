> Bundler permet d'exécuter des version de gem différentes pour chaque projet

Utilisation : Se placer dans le dossier du projet, et créer le fichier de dépendance "Gemfile" avec :

## Créer le Gemfile

```
bundler init
```

## Gemfile

```
# A sample Gemfile
source "https://rubygems.org"

gem "sass", "~> 3.2.14" # 3.2.X
gem "compass", "~> 0.12.2" # 0.12.X
```

Installer les versions correspondants au projet avec la commande suivante (Plusieurs version de gem peuvent cohabiter).
Un fichier Gemfile.lock sera créé, *ne pas le supprimer*

## Installer ou mettre à jour les gem du projet

```
bundler install
```

```
bundler update
```

## Lancer compass

```
bundler exec compass watch
```