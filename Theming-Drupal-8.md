## Les bases

* [Debug](d8-Debug)
* [[Configuration de Drupal 8 pour développer]]
* [Drush](d8-Drush)
* [Créer un theme](d8---Créer-un-theme)
* [[Libraries (CSS, JS)]]
* [[Twig]]


## Images responsive

* _Responsive images_, utiliser _*.breakpoints.yml_ et le module pour créer un formateur ([Source](https://www.drupal.org/docs/8/mobile-guide/responsive-images-in-drupal-8))
* https://www.unleashed-technologies.com/blog/2017/06/15/responsive-image

> Utilise la balise `<picture> / <source>`.




## Snippets

* [Global](d8-global)
* [Blocks](d8-Blocks)
* [Fields](d8-fields)
* [Nodes](d8-Node)
* [Forms](d8-forms)
* [Views](d8-views)
* [Media](d8-media)
* [Menu](d8-menu)
* [Paragraph](d8-paragraph)
* [CKEditor](d8-ckeditor)
* [Custom template](d8-custom-template)
* [Chaine t()](d8-t)
* [Générer du markup HTML](d8-markup-html)

## Ressources

* [Theming Drupal 8 (officiel)](https://www.drupal.org/docs/8/theming)
* [Support de formation drupal 8](http://formations.happyculture.coop/support-formation-d8/)
* [Coding standards](https://www.drupal.org/docs/develop/standards)

## Supprimer les modules manquant

```
drush sql-query "DELETE FROM key_value WHERE collection='system.schema' AND name='MODULE_NAME';"
```