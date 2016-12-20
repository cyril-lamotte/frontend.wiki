Le périmètre de test navigateurs est basé sur les parts de marché, il évolue régulièrement :

Navigateurs       | Version
------------------|------------------------
Google Chrome     | Dernière version stable
Mozilla Firefox   | Dernière version stable
Microsoft Edge    | Dernière version stable
Safari (Mac)      | Dernière version stable
Internet Explorer | 11
Safari (iOS)      | iOS 9+
Android           | 4+

* [Part de marché des navigateurs en France](http://gs.statcounter.com/#browser_version_partially_combined-FR-monthly-201601-201612)
* [Part de marché des versions d'android](https://developer.android.com/about/dashboards/index.html)


> Les navigateur modernes (Firefox, Chrome, IE11) se mettent désormais à jour automatiquement de façon transparente pour l'utilisateur, c'est pourquoi le périmètre ne s’étend qu'à la dernière version stable.

> Politique de support de Microsoft pour Internet Explorer : https://support.microsoft.com/fr-fr/gp/microsoft-internet-explorer

## Degrés de support des navigateurs

Les navigateurs actuels ont des capacités différentes. Le support ne signifie pas que le rendu sera identique sur chaque navigateur cible. 

Notre stratégie de support est de proposer la meilleure expérience possible selon les capacités du navigateur de l'utilisateur. Dans tous les cas, la disponibilité et l'accessibilité des contenus est la priorité.

Deux approches sont utilisées, l'_amélioration progressive_ et la _dégradation élégante_.

### Amélioration progressive

L'_Amélioration progressive_ peut permettre d'ajouter des fonctionnalités à un navigateur disposant de capacité particulières. Il est possible de déceler par exemple, si un navigateur est capable de gérer les interactions tactiles (ex: tablettes), et ainsi, proposer une interface adaptée à ces possibilités.


### Dégradation élégante

La _Dégradation élégante_ au contraire, propose de base une fonctionnalité et permet au navigateur ne la supportant pas d'avoir accès au même contenu avec un rendu visuel dégradé. Par exemple, sur certains anciens navigateurs, un coins arrondi devient carré, un fond en dégradé, devient uni, une animation est remplacée par une image fixe...


### Les degrés de support

**Degrés A :** Navigateur moderne, il permet d'avoir un rendu visuel poussé, retranscrivant fidèlement le design initial.
> Ex: Google Chrome, Mozilla Firefox, Safari Mac, Internet Explorer 10...

**Degrés B :** Navigateur ancien (d'au moins 3 générations ou plus), fonctionnellement identique au degré A, mais le rendu visuel de certain composant peut être dégradé par rapport au design initial.
> Ex: Internet Explorer 8

**Degrés C :** Navigateur antique ou rare, le contenu est prioritairement affiché, mais certaines fonctionnalités avancées peuvent être désactivées pour un maintient des performances et de l'accessibilité.
> Ex: Internet Explorer 6 et 7, Safari Windows, navigateurs n'étant plus mis à jour, navigateurs rares.