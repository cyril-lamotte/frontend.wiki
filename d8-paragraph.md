## Accès

```php
$paragraph->getType();
$paragraph->field_name->value

// Get current node id.
$nid = $paragraph->parent_id->value;
```


```php
/**
 * Implements hook_preprocess_hook().
 */
function mytheme_preprocess_paragraph(&$variables) {

  /** @var \Drupal\paragraphs\Entity\Paragraph $paragraph */
  $paragraph = $variables['paragraph'];

  // Get type.
  $type = $paragraph->getType();

  // Get field for twig. (field field_style here)
  $style = $paragraph->field_style->value;
  if ($style) {
    $variables['style'] = 'style-' . Html::getClass($style);
  }

  // Get current node id.
  $nid = $paragraph->parent_id->value;

}

```
