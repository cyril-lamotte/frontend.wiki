
> Après avoir créer le menu, un _block_ est automatiquement généré. Le placer dans la région adaptée.

## Code : Afficher un menu

```php
// Display menu
$menu_tree = menu_tree_output( menu_tree_all_data('menu-nom-systeme') );
print drupal_render($menu_tree);
```

```php
// Display localized menu
$menu_tree = menu_tree_output( i18n_menu_localize_tree( menu_tree_all_data('menu-nom-systeme') ));
print drupal_render($menu_tree);
```