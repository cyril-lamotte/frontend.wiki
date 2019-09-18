```php
use Drupal\Core\Routing\RouteMatchInterface;

/**
 * Implements hook_help().
 */
 function my_module_help($route_name, RouteMatchInterface $route_match) {
  switch ($route_name) {
    // Main module help for the my_module module.
    case 'help.page.my_module':

      $output = "
      <h2>Lorem ipsum</h2>
      ";

      return $output;

    default:
  }
}
```