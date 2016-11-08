[Drush](http://drush.ws/) permet d'exécuter des commande pour Drupal en ligne de commande.

> Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.

## Cache

```
# Vider tous les caches
drush cc all

# Vider le cache des thèmes
drush cc theme-registry
```


## Mettre à jour la configuration de Drupal

```
# Mettre à jour Drupal
drush up

# Configuration de drush
drush status

# Obtenir un lien de connexion admin
drush uli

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
# Features status
drush features

# Revert all features (code >> db)
drush fra -y

# Update features (db >> code)
drush features-update -y
```

## Modules

```
# Liste des modules activés
drush pm-list --type=Module --status=enabled

# Télécharger un module
drush dl devel --destination=sites/all/modules/custom/contrib

# Choisir la version à installer
drush dl --select simplehtmldom


# Activer un module
drush en devel_themer -y

# désactiver un module
drush dis devel_themer -y

# Désinstaller un module
drush pm-uninstall simplehtmldom
```

## Script de récupération

```sh
#!/bin/bash

echo ""
echo "Activation des modules..."
drush en master -y

echo ""
echo "Application des features..."
drush fra -y

echo ""
echo "Configuration performances..."

# Do not group CSS & JS
drush vset preprocess_css 0 --yes
drush vset preprocess_js 0 --yes

echo ""
echo "Vider les caches..."
drush cc all
```
