## Utilities

```php
use Drupal\views\Views;

// Get view's title.
$variables['title'] = $view->getTitle();

// Get view's display.
$view->current_display
```

## Preprocess fields

```php
use Drupal\Component\Utility\Html;

function YOURTHEME_preprocess_views_view_fields(&$variables) {
  
  // Shortcuts.
  $fields = $variables['fields'];
  $view = $variables['view'];

  // Get view's id.
  $viewId = Html::cleanCssIdentifier($view->id());

  // Get fields names.
  kint(array_keys($fields));


  // Update wrapper ('' = remove) .
  $fields['title']->wrapper_element = '';

  // Update tag.
  $fields['title']->element_type = 'h3';

  // Add classes.
  $attributes['class'] = array('new-class');
  $fields['title']->element_attributes = new Attribute($attributes);

}
```

> [function template_preprocess_views_view_fields](https://api.drupal.org/api/drupal/core%21modules%21views%21views.theme.inc/function/template_preprocess_views_view_fields/8.4.x)


## Preprocess field

```php
function YOURTHEME_preprocess_views_view_field(&$variables) {

  // Print all the keys to see what you have available.
  print_r(array_keys($variables));

  // Name of the field
  echo $variables['field']->field;

  // Do something based on the name of the field.
  if ($variables['field']->field == 'field_NAME_OF_YOUR_FIELD') {

    // And OR add new variable that will be readable in your TWIG file
    $variables['new_variable'] =  "";
  }

}
```

> [function template_preprocess_field](https://api.drupal.org/api/drupal/core%21includes%21theme.inc/function/template_preprocess_field/8.4.x)