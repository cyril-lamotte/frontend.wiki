[Drush](http://drush.ws/) est un outil pour exécuter des commande dans Drupal (sans être connecté)

> Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.

## Cache

```
# Vider le cache des thèmes
drush cc theme-registry
```


## Mettre à jour Drupal

```
# Mettre à jour Drupal
drush up

# Configuration de drush
drush status

# Changer un mot de passe
drush upwd [login] --password=[password]

# Désactiver l'aggrégation CSS / JS
drush vset preprocess_css 0 --yes
drush vset preprocess_js 0 --yes

# Set default theme
drush vset theme_default theme

# Restaurer une base de donnée
drush archive-restore ./base.tar.gz

```

## Features

```
# Revert all features (code >> db)
drush -y fra

# Update features (db >> code)
drush features-update -y
```

## Modules

```
# Télécharger un module
drush dl devel_themer

# Choisir la version à installer
drush dl --select simplehtmldom


# Activer un module
drush en -y devel_themer

# désactiver un module
drush dis -y devel_themer

# Désinstaller un module
drush pm-uninstall simplehtmldom
```

##