## Outils

* [Drush](http://drush.ws/) &mdash; Exécuter des commandes pour Drupal (ex: vider les caches)
* [Tools, best practices and conventions](https://www.drupal.org/node/341707)


## Templating

* Afficher une variable php avec `kpr($var);` (nécessite devel)


## JavaScript

```js
// Déclaration d'une fonction "MA_FONCTION"
Drupal.theme.prototype.MA_FONCTION = function(arg1, arg2) {
  ...
}

// Exécution de "MA_FONCTION"
Drupal.theme('MA_FONCTION', 10, 'lorem ipsum');
```