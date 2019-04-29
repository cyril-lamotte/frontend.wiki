
```php
// Get & set title.
$node->getTitle()
$node->setTitle();

// In the preprocess.
$variables['label'] = 'New title';

// Field value
$node->get('field_name')->getString();
$node->get('field_name')->getValue()[0]['value'];
```