## Créer un nom de class valide

```php
use Drupal\Component\Utility\Html;

Html::getClass($variable);
```

## Inclure les fichiers d'un dossier

```php
define('THEME_PATH', drupal_get_path('theme', 'bab'));

/* Import all lib files. */
$lib_files = glob(THEME_PATH . "/lib/*.inc");
foreach ($lib_files as $filename) {
  include_once($filename);
}
```

## L'utilisateur est-il identifié ?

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