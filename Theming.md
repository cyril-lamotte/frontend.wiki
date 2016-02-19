## Étapes de theming :

- Créer le dossier du theme dans `sites\all\themes`
- Créer un logo (`logo.png`) & un screenshot (`screenshot.png` 294x219)  à la racine du thème
- Créer le [fichier info](Drupal   info) (`nom-du-theme.info`)
- S'assurer d'avoir une version récente de jQuery et pas d'erreur JS.
- Insérer les fonctions de template de base.
- Insérer les blocs dans les régions.
- Créer les features si nécessaire + les ajouter dans le master.



* [[Drupal - Theme function]]
* [[Drupal - theme_button]]
* [[Drupal - theme_css_alter]]
* [[Drupal - theme_js_alter]]

## Hook - Liste des CSS

```php
/**
 * Implements hook_css_alter().
 * Remove CSS
 */
function theme_css_alter(&$css) {

  unset($css['sites/all/modules/contrib/ctools/css/modal.css']);
  unset($css['sites/all/modules/custom/distrib/modal_forms/css/modal_forms_popup.css']);

}
```