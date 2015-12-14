## Afficher un _block_

```php
// Get block infos (like title)
$blockInfos = block_load('block', 1);
print $blockInfos->title;
```

```php
// Bloc drupal "1"
$block = module_invoke('block', 'block_view', 1);
print render($block['content']);
```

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