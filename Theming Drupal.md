## Arborescence utile

Fichier | Description
--------|-------------
modules/system/html.tpl.php | Base des pages (html / head)


## Outils

* [Drush](http://drush.ws/) &mdash; Exécuter des commandes pour Drupal (ex: vider les caches)
* [Tools, best practices and conventions](https://www.drupal.org/node/341707)


## A penser

* Prévoir un style adapté pour les onglets d'admin
* Page active : Dans un menu de navigation, utiliser la classe « active » pour les liens indiquant la page courante.
* Pair / Impair : pour appliquer un style une fois sur deux, utiliser les classes « odd » / « even » (Ex : Lignes d'un tableau)

> **Ne pas utiliser** certains noms de classe utilisés par Drupal ([Standard Drupal core styles and classes](https://www.drupal.org/node/388372)).
> Et une liste non exhaustive par ordre alphabétique :

```html
home
logged-in
```
