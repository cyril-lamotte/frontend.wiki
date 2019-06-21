
## Templates

Si un preprocess_node__<type de contenu> existe, alors dans les autres viewmode que full, le mauvais template est appelé.
Il faut utiliser preprocess_node et tester le type de contenu pour éxécuter le code voulu. Dans ce cas, le bon template sera appelé.

## Accès

```php
// Get & set title.
$node->getTitle()
$node->setTitle();

// In the preprocess.
$variables['label'] = 'New title';

// Field value
if ($node->hasField('field_name')) {}
$node->get('field_name')->getString();
$node->get('field_name')->getValue()[0]['value'];

// Get content type label.
$node->type->entity->label();

// Get URL.
$node->toUrl();
```