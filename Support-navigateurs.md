## Périmètre de test

Le périmètre de test navigateurs évolue régulièrement, la base étant la 
[Référence établie par Yahoo!](http://yuilibrary.com/yui/environments/). On adapte légèrement ce spectre (
> [Part de marché des navigateurs en France](http://gs.statcounter.com/#browser_version_partially_combined-FR-monthly-201210-201310)) :

* Internet Explorer : 7+
* Firefox : Dernière version stable
* Chrome : Dernière version stable
* Safari : Dernière version stable (desktop)
* Supports tactiles
 * iPhone iOS 6
 * Android 2.3

> Cette liste peut être élargie sur demande (avec surcoût potentiel notamment pour un test IE6)

## Degrés de support des navigateurs

Dans les 10 premières années du développement web professionnel, le support des navigateurs était binaire : Supportez-vous tel navigateur donné ? Si la réponse était "Non", l'accès au site était souvent empêché.

Dans le développement web moderne, nous devons supporter _tout_ les navigateurs. Choisir d'exclure un segment d'utilisateurs est inapproprié et n'est pas nécessaire avec une stratégie de "_degrés de support_".

Cette stratégie offre deux idées fondamentales :
* Une définition plus large et plus souple du "support".
* Une notion de "degrés" de support

### Que veut dire "Support" ?
