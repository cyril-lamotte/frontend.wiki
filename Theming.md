# Drupal 7

## Coding standards

### PHP

* [Drupal coding standards](https://www.drupal.org/coding-standards)
* [API documentation and comment standards](https://www.drupal.org/node/1354)

### JavaScript

* [Drupal JavaScript coding standards](https://www.drupal.org/node/172169)
* [JavaScript API documentation and comment standards](https://www.drupal.org/node/2183405)
* [[Drupal - JavaScript]]


## Créer un thème

- Créer le dossier du theme dans `sites\all\themes`
- Créer un logo (`logo.png`) & un screenshot (`screenshot.png` 294x219)  à la racine du thème
- Créer le [fichier info](Drupal   info) (`nom-du-theme.info`)
- S'assurer d'avoir une version récente de jQuery et pas d'erreur JS.
- Ajouter les modules & `features` dans le `master`.

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)

## Hooks

### HTML

* [Gérer et ordonner les CSS](Drupal---theme_css_alter)
* [Gérer et ordonner les JavaScripts](Drupal---theme_js_alter)
* [Supprimer des balises du `head`](Drupal---hook_html_head_ater)
* [Meta](Drupal---Meta)

### Formulaires

* [Thèmer les formulaires](Drupal---Forms)
* [Ajouter le type `button`](Drupal---theme_button)


### Menus / navigation

* [Thèmer le breadcrumb](Drupal---Breadcrumb)
* [Menu](Drupal---Menu)

### Templates

* [Créer et utiliser des templates](Drupal---Theme-function)
* [field.tpl.php simplifié](Drupal---field.tpl.php-simplifié) 
* [Avoir une classe type de contenu + view mode](Drupal---Classe-type-de-contenu-+-view-mode)
* [Ajouter une variable dans page.tpl.php](Drupal---Ajouter-une-variable-dans-page.tpl.php)
* [Page 404](Drupal---Page-404)
* [Block](Drupal---Block)
* [Views](Drupal---Views)
* [Region](Drupal---Region)

### Composants de base

* [Image](Drupal---Image)
* [Lien](Drupal---Lien)

### Autres

* [Modifier le bloc de langue par défaut](Drupal---theme_links__locale_block)

## A trier

[[Templating]]


## Fonctions

### Récupérer le chemin du thème en php & JavaScript

```php
drupal_get_path('theme', 'my_theme')
```

```php
function mytheme_preprocess_page(&$vars) {

  // Send theme path to JS
  drupal_add_js('jQuery.extend(Drupal.settings, { "pathToTheme": "' . path_to_theme() . '" });', 'inline');
}
```

```js
// Theme path
Drupal.settings.basePath + Drupal.settings.pathToTheme
```


### Nom de classe CSS valide 

```js
drupal_clean_css_identifier($string);
```

### Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)
* `admin/reports/dblog` pour visualiser les messages
* [Crash avec node_modules](Drupal---Crash-node_modules)
* [`cache_field` bug](Drupal - cache_field bug)

### Settings

```php
$conf['cache'] = 0;
$conf['page_compression'] = 0;
$conf['preprocess_css'] = 0;
$conf['preprocess_js'] = 0;
$conf['theme_debug'] = 1;
$conf['error_level'] = 2;

$conf['stage_file_proxy_origin'] = 'http://www.caissedesdepots.fr';
```