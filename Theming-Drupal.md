## Templating

* Afficher une variable php avec `kpr($var);` (nécessite devel)

## Drush

[Drush](http://drush.ws/) est un outil pour exécuter des commande dans Drupal (sans être connecté)

```
# Vider le cache des thèmes
drush cc theme-registry
```

> Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.


```
# Télécharger un module
drush dl devel_themer

# Activer un module
drush en -y devel_themer
```

## JavaScript

```js
// Déclaration d'une fonction "MA_FONCTION"
Drupal.theme.prototype.MA_FONCTION = function(arg1, arg2) {
  ...
}

// Exécution de "MA_FONCTION"
Drupal.theme('MA_FONCTION', 10, 'lorem ipsum');
```

```js
  // Récupérer le chemin du thème
  window.themePath = '';

  if ( typeof Drupal != "undefined" )
    window.themePath = Drupal.settings.basePath + Drupal.settings.pathToTheme;
```

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
