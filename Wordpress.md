## Ressources

* https://codex.wordpress.org/Theme_Development
* https://developer.wordpress.org/themes/basics/template-hierarchy/

## URL du thème enfant

> Revient à récupérer l'adresse de la CSS.

Dans `functions.php` :

```php
define('CHILD_DIR', get_stylesheet_directory_uri());
```