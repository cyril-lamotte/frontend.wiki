## Référentiels

* [RGAA v3 2017](http://references.modernisation.gouv.fr/rgaa-accessibilite/criteres.html)
* [Référentiel mobile](https://github.com/DISIC/referentiel-mobile-tactile)
* [ARIA Design patterns](https://www.w3.org/TR/wai-aria-practices/#aria_ex)

> **Dérogation :** Possibilité d'ajouter une dérogation pour aménagement déraisonnable. (Source : JPV, liste GTA)

## Points globaux

* La zone d'en-tête de la page possède un rôle ARIA `banner`
* Le menu de navigation principal possède un rôle ARIA `navigation`
* La zone de contenu principal possède un rôle ARIA `main`
* La zone de pied de page possède un rôle ARIA `contentinfo`
* Le moteur de recherche sur le site possède un rôle ARIA `search`
* [Danger! ARIA tabs](http://simplyaccessible.com/article/danger-aria-tabs/)


### Recommandations par type de page

* [Résultat de recherche](A11y-Résultat-de-recherche)
* [[Page-type Accessibilité]] (Contenu)

### Recommandations techniques

- [[Images]]
- [[Skip-links]]


## Player vidéo

* [Paypal](https://github.com/paypal/accessible-html5-video-player) (pas d'audio description)
* [MFPvideoPlayer](http://access42.net/MFP-lecteur-video-accessible.html?lang=fr) ou [sources sur Github](https://github.com/access42/MFPvideoPlayer)


## Changement de contexte

> Ressource : http://references.modernisation.gouv.fr/rgaa-accessibilite/glossaire.html#changement-de-contexte

Par exemple, les listes de sélection qui entraînent un rechargement de la page à la sélection d'une option provoque un changement de contexte (modification majeur de la page sans intervention d'un utilisateur).
**L'utilisateur doit être averti ou doit être en contrôle.**


## Outils pour tester l'accessibilité

* [pa11y test automatiques d'accessibilité](https://github.com/nature/pa11y) (Sur linux)
* [Support des attributs ARIA par les lecteurs d'écran](http://blog.atalan.fr/support-des-attributs-aria-par-les-lecteurs-decran/)
* [Contrast Analyser](http://www.paciellogroup.com/resources/contrastAnalyser)
* Extensions Firefox
  - [HTML validator](https://addons.mozilla.org/fr/firefox/addon/html-validator/)
  - [Wave toolbar](http://wave.webaim.org/toolbar/)
  - [Web developer](https://addons.mozilla.org/fr/firefox/addon/web-developer/)
* Extension Internet Explorer
  - [Web Accessibility Toolbar](http://www.paciellogroup.com/resources/wat/ie)


### Lecteurs d'écrans

Lecteur                                       | Test
----------------------------------------------|---------------------------------
[NVDA](http://www.nvda-fr.org/download.php)   | Dernière version + Firefox
[Jaws](http://www.freedomscientific.com/downloads/demo/FS-demo-downloads.asp) | Version n-1 + IE9
[Voix 'Virginie'](http://dl.free.fr/getfile.pl?file=/MSqbyVaB/3-RSSolo4FrenchVirginie.exe) | Voix plus agréable

> [Base de référence](http://references.modernisation.gouv.fr/rgaa-accessibilite/base-de-reference.html)

## Autres ressources

* [Modèles de documents RGAA 3](https://github.com/DISIC/rgaa_modeles_documents)
* [Méthodologie de test RGAA 3](http://disic.github.io/rgaa_methodologie)
* Les [Techniques WCAG](http://www.w3.org/TR/WCAG20-TECHS/Overview.html#contents)
* [Guide du contributeur](http://disic.github.io/guide-contribuer_accessible/index.html)
* [Github DISIC](https://github.com/disic)
* [Tester avec NVDA](http://webaim.org/blog/testing-with-the-nvda-screen-reader/?utm_content=buffer50a9b&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
* [Module Drupal tota11y](http://gogrow.org/tutorials/tota11y)
* [Tooltip accessible Dialog](https://github.com/nico3333fr/jquery-accessible-dialog-tooltip-aria)
* [Tooltip accessible Van11y](https://github.com/nico3333fr/van11y-accessible-simple-tooltip-aria)
* [Modale accessible](http://humaan.com/modaal/)
* [Présentation audit d'accessibilité](https://a42formations.gitlab.io/auditeur/#D1)
* [Ressources RGAA](https://gta2017.access42.net/2/ressources/)

## Exemples de sites labellisés

* [service-public.fr](https://www.service-public.fr/)

## Entreprises

* [Temesis](http://temesis.com/) - Pilote le RGAA
* [Access42](http://access42.net/) - A piloté l'écriture du référentiel Accessiweb