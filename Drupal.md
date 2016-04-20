
## Récupérer le chemin du thème

```php
drupal_get_path('theme', 'my_theme')
```


## Éviter les crash avec `node_modules`

Ajouter `|node_modules` dans `drupal\includes\file.inc` dans l'attribut nomask (ligne 2109)

```php
'nomask' => '/(\.\.?|CVS|node_modules)$/',
```

:page_facing_up: Patch

[Patch file.inc.patch](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/tools/Drupal/patches/file.inc.patch)

## Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)
* `admin/reports/dblog` pour visualiser les messages

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
