
> Après avoir créer le menu, un _block_ est automatiquement généré. Le placer dans la région adaptée.

## Code : Afficher un menu

```php
// Display menu
$menu_tree = menu_tree_output( menu_tree_all_data('menu-nom-technique') );
print drupal_render($menu_tree);
```