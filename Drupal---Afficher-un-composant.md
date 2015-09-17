
## Région

```php
<?php
  // Display "top" region
  print render($page['top']);
?>
```


##  Afficher un lien `l()`

```php
// Lien
print l('Accueil', $base_url, array('attributes' => array('class' => 'nav-home', 'title' => 'Accueil')));
```
