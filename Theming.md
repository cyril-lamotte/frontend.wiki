## Créer un thème

- Créer le dossier du theme dans `sites\all\themes`
- Créer un logo (`logo.png`) & un screenshot (`screenshot.png` 294x219)  à la racine du thème
- Créer le [fichier info](Drupal   info) (`nom-du-theme.info`)
- S'assurer d'avoir une version récente de jQuery et pas d'erreur JS.
- Insérer les fonctions de template de base.
- Insérer les blocs dans les régions.
- Ajouter les modules dans le `master`.

## Ressources

* [Tools, best practices and conventions](https://www.drupal.org/node/341707)
* [Community Documentation](https://www.drupal.org/documentation/theme)
* [The Definitive Guide to Drupal 7](http://themery.com/dgd7)

## Hooks

* [[Drupal - Theme function]] - Créer et utiliser des templates
* [[Drupal - theme_button]] - Ajouter le type `button`
* [[Drupal - theme_css_alter]] - Retirer les css par défaut
* [[Drupal - theme_js_alter]] - Ordonner les JavaScripts
* [[Drupal - hook_html_head_ater]] - Supprimer des balises dans le `head`
* [[Drupal - theme_links__locale_block]] - Modifier le bloc de langue par défaut
* [[Drupal - Forms]] - Thèmer les formulaires
* [Thèmer le breadcrumb](Drupal - Breadcrumb)


## Fonctions

### Récupérer le chemin du thème

```php
drupal_get_path('theme', 'my_theme')
```

### Debug

* Afficher une variable php avec `kpr($var);` (nécessite devel)
* `admin/reports/dblog` pour visualiser les messages


## Protips

* [Crash avec node_modules](Drupal---Crash-node_modules)