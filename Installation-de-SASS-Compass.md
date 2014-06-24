* Télécharger Ruby sur http://rubyinstaller.org
* Installer SASS avec : `gem install sass`
* Installer Compass avec : `gem install compass`

> Vérifier le numéro de version installée avec `ruby -v`, `sass -v`, `compass -v`

## Plugins

Plugin | Description | Installation
-------|-------------|-------------
[Globbing](https://github.com/chriseppstein/sass-globbing) | Importer un dossier en un seul '@import' | `gem install sass-globbing`
[Bundler](http://bundler.io/) | Gestion des dépendances | `gem install bundler`

### Aide sur bundler
Utilisation : Se placer dans le dossier du projet, et créer le fichier de dépendance "Gemfile" avec :

```
bundler init
```

Editer le fichier avec les dépendances :

```
# A sample Gemfile
source "https://rubygems.org"

gem "sass", "~> 3.2.14" # 3.2.X
gem "compass", "~> 0.12.2" # 0.12.X
gem "sass-globbing"
```

Installer les versions correspondants au projet avec la commande suivante (Plusieurs version de gem peuvent cohabiter).
Un fichier Gemfile.lock sera créé, *ne pas le supprimer*

```
bundler install
```

```
bundler update
```