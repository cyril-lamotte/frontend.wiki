
```php
dpm($variables['items']);
kint($variables['items']); // Mise en forme avancée.
print gettype($variables['more']); // Obtenir le type de la variable.
print get_class($view); // Obtenir le nom de la classe de l'objet.
```

> `kint` Nécessite le module `devel`.

> Ajouter `exit;` juste après `kint($var);` pour visualiser les gros tableaux.

## Voir les erreurs

```
drush ws --tail

cd /var/log/httpd/
tail -f error_log
```