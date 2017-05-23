## Configuration minimale

> Installer php 5.6, pdo, gd etc...

```bash
# CentOS / RHEL 7.x:
 
rpm -Uvh https://mirror.webtatic.com/yum/el7/epel-release.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

yum install -y php56w php56w-opcache php56w-xml php56w-mcrypt php56w-gd php56w-devel php56w-mysql php56w-intl php56w-mbstring
```

```bash
php -v # Vérifier que php est bien installé.
```

## Installer Drupal

1. [Installer composer](https://getcomposer.org)

1. [Installer drush](http://docs.drush.org/en/master/install/#install-a-site-local-drush)

    Copier `examples/drush.wrapper/drush.wrapper` vers la racine de drupal (`/web` par défaut)

    > drush est maintentant accessible avec `./drush`.

## Mettre à jour Drupal

```bash
composer update drupal/core --with-dependencies
```

## Désactiver le cache

> Source : [Désactiver le cache twig et activer le debug](https://www.drupal.org/node/2598914)

1. Copier et renommer `sites/example.settings.local.php` en `sites/default/settings.local.php`.

***

2. Éditer 'settings.php' et décommenter les lignes suivantes pour inclure les paramètre locaux :

```php
if (file_exists(__DIR__ . '/settings.local.php')) {
  include __DIR__ . '/settings.local.php';
}
```

Ajouter les dossiers à ignorer lors du scan de Drupal :

```php
$settings['file_scan_ignore_directories'] = [
  'node_modules',
  'bower_components',
];
```

***

3. Éditer `settings.local.php`

Décommenter ces lignes :

```php
$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';

$settings['cache']['bins']['render'] = 'cache.backend.null';
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';
```

Désactiver l'aggregation des CSS et JS :

```php
/**
 * Disable CSS and JS aggregation.
 */
$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;
```

***

4. Éditer `development.services.yml` et ajouter :

```yml
parameters:
  twig.config:
    debug: true
    auto_reload: true
    cache: false
```

5. Vider le cache avec `drush cr`


## Afficher toutes les erreurs durant le développement

* [Show all errors while developing](https://www.drupal.org/node/1056468)