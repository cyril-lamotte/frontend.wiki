[Drush](http://drush.ws/) permet d'exécuter des commande pour Drupal en ligne de commande.

> Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.

## Cache

```bash
# Vider tous les caches
drush cr

```

## Configuration de Drupal

```bash
# Mettre à jour Drupal
drush up

# Configuration de drush
drush status

# Obtenir un lien de connexion admin
drush uli

# Changer un mot de passe
drush upwd [login] --password=[password]

# Importer une configuration
drush cim --source=/path/to/support/config/staging/

# Exporter la configuration
drush cex -y
```

## Module

```bash
# Activer un module
drush en <module_name>

# Activer un module
drush pm-uninstall <module_name>
```