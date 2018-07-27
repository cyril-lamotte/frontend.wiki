
## Traduire un texte avec un lien

```php
$good = t('Read about the t function <a href="@api">here</a>', array('@api' => 'https://api.drupal.org'));
```

## Twig

```twig
{{ 'Name'|t }}
```