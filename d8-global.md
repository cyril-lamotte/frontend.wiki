
```php
// Is logged ?
if (\Drupal::currentUser()->isAuthenticated()) {...}
```

## Titre de la page

```php
// Get page title.
$request = \Drupal::request();
if ($route = $request->attributes->get(\Symfony\Cmf\Component\Routing\RouteObjectInterface::ROUTE_OBJECT)) {
  $title = \Drupal::service('title_resolver')->getTitle($request, $route);
}
```

## Type du n&oelig;ud de la page courante

```php
// Get node type.
$node = \Drupal::routeMatch()->getParameter('node') ?? FALSE;
if ($node) {
  $node_type = $node->bundle();
}
```