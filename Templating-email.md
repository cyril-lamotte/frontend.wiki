## Ressources

> Le moteur de rendu d'Outlook est _Word_

* [Support du HTML et CSS dans les clients email courants](http://www.campaignmonitor.com/css/)
* [Email-a-table.fr - Règles d'intégration](http://email-a-table.fr/ressources-techniques/regles-dintegration)
* Responsive Email Framework : http://zurb.com/ink/

> [Template email de base](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/templates/email/email.html)

> [[Template email Élements]]

* Les `line-height` doivent être définis en px (Outlook les ignore les valeurs sans unité)
* Outlook ne gère pas les padding sur les `<p>` ou les `<hx>`
* Les marges CSS en ligne `style="margin:..."` sont filtrées par _Outlook.com_ 

## Périmètre de test

Type            | Exemple
----------------|-----------------------------------
Webmails        | Gmail, Outlook.com, Yahoo, Zimbra
Clients lourds  | Outlook, Thunderbird
Apps            | Apple Mail (iOS) / App Gmail*

(*) Ne gère pas le responsive design


## Webfonts

> Les polices custom sont peu supportées ([support de font-face](https://www.campaignmonitor.com/css/text-fonts/font-face/))

```html
<link href="http://fonts.googleapis.com/css?family=Open+Sans" rel="stylesheet" type="text/css">
```

## :wheelchair: Accessibilité

Le codage HTML des emails étant particulièrement difficile à rendre accessible en regard du support des différents clients mail, il est conseillé d'**envoyer en option une version texte de l'email et/ou de proposer un contenu équivalent en ligne (Source GTA)**.

* Ajouter `role="presentation"` sur les tableaux de mise en page
* Maintenir un ordre de lecture logique
* Maintenir un bon niveau de contraste
* Utiliser des niveaux de titres
* Insérer des alternatives textuelles aux images
* Avoir des liens explicites

## Contraintes design

* Pas de police custom ([supporté sur une poignée de navigateurs](https://www.campaignmonitor.com/css/text-fonts/font-face/))
* La mise au point d'emails compatibles est très complexe, il est nécessaire de rester simple dans la mise ne page.
* Ne pas superposer du texte éditable sur une image.
* Largeur de `600px` maximum.

## Envoyer un mail HTML avec Outlook

- Nouveau message / Onglet format du texte = HTML
- Insertion / Un fichier / Sélectionner le fichier HTML / Dans la fenêtre, choisir "Insérer comme texte" dans le bouton de validation.

> Source : https://www.learnup.fr/index.php/tutoriels/microsoft-office/267-creer-un-mail-outlook-a-partir-d-une-source-html
