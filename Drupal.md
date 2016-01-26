
## Récupérer le chemin du sous-thème

```php
drupal_get_path('theme', 'my_theme')
```


## Éviter les crash avec `node_modules`

Ajouter `|node_modules` dans `file.inc` dans l'attribut nomast (ligne 2109)

```php
'nomask' => '/(\.\.?|CVS|node_modules)$/',
```

## Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)
* `admin/reports/dblog` pour visualiser les messages

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)
* [Styleguide](https://www.drupal.org/documentation/modules/styleguide)