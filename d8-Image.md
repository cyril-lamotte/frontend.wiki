
## Afficher une image depuis un twig

```twig
<img src="{{ base_path ~ directory }}/assets/img/image.svg" [...] />
```


## Récupérer l'url d'une image stylée

```php
// Get image styled URL.
$image = \Drupal\file\Entity\File::load($elu->field_image->target_id);
$file_uri = $image->getFileUri();
$file_url = ImageStyle::load('elu_large')->buildUrl($file_uri);
$variables['image_url'] = $file_url;
```