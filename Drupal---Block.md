## Afficher un _block_

```php
// Display block 
$block = module_invoke('views', 'block_view', '[block-name]');
print render($block['content']);
```
