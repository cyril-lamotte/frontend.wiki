## Render array

```php
$link = [
  '#type' => 'link',
  '#title' => $image,
  '#url' => $node->url(),
];
```

```php
use Drupal\Core\Url;
use Drupal\Core\Link;

// $url = 'https://...'.
$url = Url::fromUri($url);
$link = Link::fromTextAndUrl('Text label', $url);
$link = $link->toRenderable();
$link['#attributes'] = array(
  'title' => 'Text label' . ' ' . t('(new window)'),
  'target' => '_blank',
);
```