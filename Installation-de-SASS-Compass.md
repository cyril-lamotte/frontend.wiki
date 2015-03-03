1. Télécharger Ruby sur http://rubyinstaller.org
2. Installer [Bundler](http://bundler.io/) : `gem install bundler` [[Configuration de Bundler]]
3. Aller dans le dossier du projet (qui doit contenir un fichier Gemfile) et exécuter `bundler install` / ou `bundler update`. Toutes les dépendances seront installées.

> Installer le DevKit Ruby ([Procédure d'installation](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit)) [TODO: Vérifier que c'est nécessaire]

## Commandes

Description                   | Commande
------------------------------|-----------------------------------
Versions installée            | `ruby -v`, `sass -v`, `compass -v`
Liste des gems installées     | `gem list`
Mettre à jour les gems        | `gem update`
Installer une gem             | `gem install compass`
