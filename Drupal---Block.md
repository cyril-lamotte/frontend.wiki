## Afficher un _block_

```php
// Display block 
$block = module_invoke('views', 'block_view', '[block-name]');
print render($block['content']);
```

```php
// Display menu block
$block = module_invoke('menu', 'block_view', 'menu-profil');
print render($block['content']);
```