
## Ajouter une CSS custom dans l'éditeur

> Ajouter ces 2 lignes dans le theme "front".

```yml
# theme.info.yml
ckeditor_stylesheets:
  - assets/css/editor.css
```

## Supprimer le h1 de la liste des formats

```php
/**
 * Implements hook_editor_js_settings_alter().
 */
/**
 * Implements hook_editor_js_settings_alter().
 */
function mytheme_editor_js_settings_alter(array &$settings) {
  $settings['editor']['formats']['rich_text']['editorSettings']['format_tags'] = "p;h2;h3;h4;h5;h6";
}
```