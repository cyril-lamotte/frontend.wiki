## Templating

* Afficher une variable php avec `kpr($var);` (nécessite devel)

## Drush

Outils pour éxécuter des commande dans Drupal (sans être connecté)

> [Drush](http://drush.ws/)

```
# Vider le cache des thèmes
drush cc theme-registry
```

> Note : Drush possède sa propre version de php, pour modifier le `memory_limit`, le `php.ini` se trouve dans le répertoire de drush.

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
