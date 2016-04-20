
## Éviter les crash avec `node_modules`

Ajouter `|node_modules` dans `drupal\includes\file.inc` dans l'attribut nomask (ligne 2109)

```php
'nomask' => '/(\.\.?|CVS|node_modules)$/',
```

:page_facing_up: [Patch file.inc.patch](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/tools/Drupal/patches/file.inc.patch)


