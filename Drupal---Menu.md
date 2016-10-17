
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

## Modifier un menu (ici le main-menu)

```php
/*
 * Implements theme_menu_tree()
 */
function theme_menu_tree__main_menu($variables) {
  return '<nav role="navigation" id="a_nav" class="navigation"><ul class="menu">' . $variables['tree'] . '</ul></nav>';
}
```

```php
/*
 * Implements theme_menu_link()
 */
function theme_menu_link__main_menu(array $variables) {
}
```
