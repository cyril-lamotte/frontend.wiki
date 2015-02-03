[Drush](http://drush.ws/) est un outil pour exécuter des commande dans Drupal (sans être connecté)

> Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.

## Cache

```
# Vider le cache des thèmes
drush cc theme-registry
```



## Modules

```
# Télécharger un module
drush dl devel_themer

# Activer un module
drush en -y devel_themer

# Désinstaller un module
drush pm-uninstall simplehtmldom
```