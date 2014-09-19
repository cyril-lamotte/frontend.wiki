## Périmètre de test

Le périmètre de test navigateurs évolue régulièrement, la base étant la 
[Référence établie par Yahoo!](http://yuilibrary.com/yui/environments/). On adapte légèrement ce spectre 
([Part de marché des navigateurs en France](http://gs.statcounter.com/#browser_version_partially_combined-FR-monthly-201401-201408)) :

* Internet Explorer : 8+
* Firefox : Dernière version stable
* Chrome : Dernière version stable
* Safari (Mac) : Dernière version stable (desktop)
* Supports tactiles
 * iPhone iOS 6
 * Android 2.3

> Cette liste peut être élargie sur demande (avec surcoût potentiel notamment pour étendre le périmètre vers les versions antérieur d'IE)

## Degrés de support des navigateurs

Dans les 10 premières années du développement web professionnel, le support des navigateurs était binaire : Supportez-vous tel navigateur donné ? Si la réponse était "Non", l'accès au site était souvent empêché.

Dans le développement web moderne, nous devons supporter _tout_ les navigateurs. Choisir d'exclure un segment d'utilisateurs est inapproprié et n'est pas nécessaire avec une stratégie de "_degrés de support_".

Cette stratégie offre deux idées fondamentales :
* Une définition plus large et plus souple du "support".
* Une notion de "degrés" de support

### Que veut dire "Support" ?

Le support ne signifie pas que tout le monde obtient la même chose. S'attendre que deux utilisateurs utilisant des navigateurs différents aient une expérience identique met en échec la reconnaissance de l'essence hétérogène du Web.
La disponibilité et l'accessibilité des contenu devrait être la priorité.

Prenons la télévision. Certains téléspectateurs pourrait avoir une TV noir & blanc. Diffuser seulement en noir & blanc - par l'approche "plus petit dénominateur commun" - assure une expérience commune mais ne profite à personne. Exclure les possesseurs de TV noir & blanc - par l'approche "Vous devez installer ceci pour utiliser" - n'est pas satisfaisant non plus.

Une stratégie de support approprié autorise tous les utilisateurs à consommer autant que leur environnement peut supporter. Cette approche - communément appelée "_Amélioration progressive_" - apporte une expérience enrichie ajoutée à un cœur accessible, sans compromettre ce cœur.

### Degrés de support

On distingue 3 _degrés de support_ :

**Degrés A :** Navigateur moderne, il permet d'avoir un rendu visuel poussé, retranscrivant fidèlement le design initial.
> Ex: Google Chrome, Mozilla Firefox, Safari Mac, Internet Explorer 10...

**Degrés B :** Navigateur ancien (d'au moins 3 générations ou plus), fonctionnellement identique au grade A, mais le rendu visuel de certain composant peut être dégradé par rapport au design initial.
> Ex: Internet Explorer 8

**Degrés C :** Navigateur antique ou rare, le contenu est prioritairement affiché, mais certaines fonctionnalités avancées peuvent être désactivées pour un maintient des performances et de l'accessibilité.
> Ex: Internet Explorer 6 et 7, navigateurs n'étant plus mis à jour, navigateurs rares.

### Amélioration progressive vs. Dégradation élégante

> En anglais : Progressive Enhancement vs. Graceful Degradation

Les concepts d'_Amélioration progressive_ et de _Dégradation élégante_ sont souvent appliquées pour décrire la stratégie de support navigateur.

L'_Amélioration progressive_ peut permettre d'ajouter des fonctionnalités à un navigateur disposant de capacité particulières. Il est possible de déceler par exemple, si un navigateur est capable de gérer les interactions tactiles (ex: tablettes), et ainsi, proposer une interface adaptée à ces possibilités.

La _Dégradation élégante_ au contraire, propose de base une fonctionnalité et permet au navigateur ne la supportant pas d'avoir accès au même contenu avec un rendu visuel dégradé. Par exemple, sur certains anciens navigateurs, un coins arrondi devient carré, un fond en dégradé, devient uni, une animation est remplacée par une image fixe...

Ces deux techniques ne sont pas incompatibles et peuvent être utilisées sur un même site web.

## Conclusion

Les degrés de support fournissent une définition du support et un cadre pour apprivoiser le monde sans cesse croissant de navigateurs et les technologies frontend.