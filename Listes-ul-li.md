
## CSS

[Exemple sur Codepen](- [Liste à bulle](https://codepen.io/cyril-lamotte/pen/wpaBer) - liste, bullets)

## Accessibilité : Quand utiliser une liste HTML ?

Une liste `ul li` doit uniquement être utilisée pour baliser une liste de liens, une liste de textes courts etc..

Si le contenu nécessite lui même une structuration (ex: titre + texte), l'utilisation d'une liste ul provoquera une sur-vocalisation du contenu. Dans ce cas, il est préférable de privilégier des textes avec titres.

> Source: Jean-Pierre Vilain (qui à piloté la rédaction du RGAA) via liste GTA (Groupe de travail d'accessibilité)

## Liste `ul li` ou liste de descriptions `dl dd` ?

Pour un contenu de ce type :

```html
<ul>
    <li>Nom : Dupont</li>
    <li>Prénom : Patrick</li>
    <li>Date et heure d'arrivé : mardi 11 décembre 2018 à 18 heures</li>
    <li>Date et heure de départ : jeudi 13 décembre 2018 à 13 heures</li>
</ul>
```

ça ne change rien pour l'utilisateur, au pire, l'utilisation des descriptions alourdirait la restitution.

```
De mon point de vue la recommandation est inutile et abusive.

Inutile parce que la liste UL fait très bien le job.

Abusive parce qu'elle demande un surcroit de travail qui ne sert strictement à rien.

Mon conseil :

Exiger de l'auditeur qu'il apporte la preuve que, faute d'utiliser des DL, des utilisateurs seraient dans l'incapacité de comprendre le récapitulatif.
Comme l'auditeur sera incapable d'apporter cette preuve, refuser la Non conformité
Ne rien changer à l'implémentation a actuelle
Envisager sérieusement de changer d'auditeur qui, à l'évidence, ne maitrise pas son sujet.
Néanmoins si vous le faite ça n'aura aucune conséquence sur l'utilisateur ça vous aura juste fait perdre du temps.
Et je ne suis pas d'accord que dans l'idéal la liste de description serait appropriée dans un contexte de cette nature.

L'apport pour l'utilisateur c'est zéro, y compris si le type était supporté. Pire cela alourdirait la restitution pour rien....
JPV
```

> Source : Jean-Pierre Vilain sur la liste GTA