
## Templates

Si un preprocess_node__<type de contenu> existe, alors dans les autres viewmode que full, le mauvais template est appelé.
Il faut utiliser preprocess_node et tester le type de contenu pour éxécuter le code voulu. Dans ce cas, le bon template sera appelé.

## Charger un node via NID:

```php
$nid = 123;
$node_storage = \Drupal::entityTypeManager()->getStorage('node');
$node = $node_storage->load($nid);
```

## Accès

```php
$node->id();
$node->getTitle();
$node->bundle();
$node->getType();

// Get content type label.
$node->type->entity->label();

// Get URL.
$node->toUrl();

// Get & set title.
$node->setTitle();

// In the preprocess.
$variables['label'] = 'New title';
```

## Field

```php
// Field value.
if ($node->hasField('field_name')) {
  $node->get('field_name')->getString();
  $node->get('field_name')->getValue()[0]['value'];
  $node->field_name->value;
}
```

## Nombre de commentaires

```php
  // Get comment count.
  $nid = $variables['node']->nid->value;
  $num_comment = db_query('SELECT comment_count FROM {comment_entity_statistics} WHERE entity_id = ' . $nid)->fetchAssoc();
  $variables['comment_count'] = $num_comment['comment_count'];
```