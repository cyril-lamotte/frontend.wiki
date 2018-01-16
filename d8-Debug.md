
```php
dpm($variables['items']);
kint($variables['items']); // Mise en forme avancée.
```

> `kint` Nécessite le module `devel`.

> Ajouter `exit;` juste après `kint($var);` pour visualiser les gros tableaux.

## Voir les erreurs

```
drush ws --tail

cd /var/log/httpd/
tail -f error_log
```