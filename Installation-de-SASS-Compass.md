> :warning: OBSOLETE, la version ruby n'est plus utilisé, ni compass

1. Télécharger Ruby sur http://rubyinstaller.org
2. Télécharger le DevKit Ruby ([Procédure d'installation](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit))
3. Installer [Bundler](http://bundler.io/) : `gem install bundler` [[Configuration de Bundler]]
4. Aller dans le dossier du projet (qui doit contenir un fichier Gemfile) et exécuter `bundler install` / ou `bundler update`. Toutes les dépendances seront installées.



## Commandes

Description                   | Commande
------------------------------|-----------------------------------
Installer une gem             | `gem install compass`
Mettre à jour les gems        | `gem update`
Liste des gems installées     | `gem list`
Versions installée            | `ruby -v`, `sass -v`, `compass -v`