## Ressources

* [cssguidelin.es](http://cssguidelin.es)

## Formatage d'une règle

* Indentation avec des espaces (pas de tabulation)
 - Les règles-enfants sont indentées
 - Un espace après le sélecteur, et après les `:` (deux points)
* Utiliser des `-` (tirets) pour délimiter les mots des noms de classe
* Saut de ligne entre chaque règle, après les accolades et après chaque propriété
* Ne pas insérer les unités lorsque c'est inutile (`margin: 0;`)
* Sélecteurs d'attribut entre guillemets

```css
/* -----------------------------------------------------------------------------
   Un commentaire pour chaque groupe de règles
----------------------------------------------------------------------------- */

.footer-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

  .footer-list > li {
    display: inline;
    padding: 0 8px;
    border-left: 1px solid #017a97;
  }

    .footer-list input[type="text"] {
      border: 1px solid #000;
    }
```


Ne pas faire :

```css
div.conteniar.bleu .conteniarbody .block.open .blockbody ul.droptrue li{clear: both;width: 96%;height: 28px;font-family: 'Open Sans', sans-serif;  font-weight:600;font-size: 13px;color: #303030;line-height: 23px;padding: 6px 0px 0px 30px;margin: 0px 0px 2px 0px;}
```

## Recommandations

* [[Interopérabilité-avec-Internet-Explorer]]

### Maintenabilité & évolutivité

* Ne pas utiliser les styles en ligne (attribut `style=""`)
* Éviter les CSS > 2000 lignes (En utilisant un préprocesseur SASS par exemple)
* Utiliser une feuille de style de mise à zéro, on privilégie [normalize.css](http://necolas.github.com/normalize.css/).
* Les zones de contenus alimentées par un CMS doivent maintenir les styles classiques des éléments de base.
(p, em, strong…) (ex : `em` doit produire de l’italique, `strong` du gras etc...
* Éviter Les sélecteurs interminables (Ex : `#site .menu #foo #bar .active {...}`)

> * Un long sélecteur implique des problèmes de performances coté navigateur client.
> * Il rend le code difficilement maintenable et réutilisable.
> * C'est trop compliqué !

* Éviter les `!important` & ne pas appliquer un style sur un id (`#foo {...}`)

> La spécificité des #id et des important est trop importante, ce qui les rend
> difficiles à surcharger (difficulté de maintenance) et oblige à étendre les
> sélecteurs ce qui n'est pas bon pour les performances (voir point précédent).

* Éviter de faire dépendre le style d’un élément de son contexte. Un élément
(par exemple un bouton) peut être déplacé n’importe où sans que son apparence
soit altérée. Une approche Orientée Objet est privilégiée.
* Ne pas utiliser de classe pour styler ET pour exécuter un JavaScript.
Le balisage ci-dessous contient deux classes ; la première est associée au style
CSS, la deuxième à une fonction JS.

```css
<div class="style-css action-javascript">...</div>
```

* Les composants créés doivent être laissés totalement libres de
largeurs, ils doivent toujours rester fluides et leurs largeurs doivent être
régies par un système de parent / de grille.

### Qualité

* [Ne pas utiliser @import](http://developer.yahoo.com/performance/rules.html#csslink).
* Toujours mettre des polices de secours dans _font-family_

```css
font-family: Arial; /* KO */
font-family: Arial, Helvetica, sans-serif; /* OK */
```

* Utiliser `box-sizing: border-box;` quand le périmètre navigateur le permet (>= IE8)
* Utiliser les sélecteurs CSS3 &mdash; [W3C : les sélecteurs](http://www.w3.org/TR/css3-selectors/#selectors)
* Ne pas utiliser d'unité pour la propriété _line-height_ `line-height: 1.4`


### Accessibilité

* Toujours utiliser les unités relatives (em ou rem) pour les polices (voir même pour les marges / breakpoints)
* Chaque élément cliquable réagit au survol ou au focus (Un soulignement ou un changement de couleur de fond).
* Pour permettre l’agrandissement des caractères, les zones accueillant du contenu textuel ne sont pas fixées en hauteur (jamais de `height`).
* Le focus des liens n’est jamais supprimé (outline par défaut) ; il peut en revanche être remplacé pas un autre effet graphique.
* Quand une image de fond est appliquée, une couleur de fond est également présente pour maintenir la lisibilité en cas d’absence de l’image ou d’agrandissement du texte.

## Sprites CSS

> Les *sprites* sont une très bonne pratique pour améliorer les performances 

Leur utilisation peut provoquer des anomalie d'accessibilité :

* Ils doivent être utilisé uniquement pour des images de décorations.
* Aucun contenu sans alternative dans l'HTML ne doit être présent sur l'image.
* L'agrandissement des caractères à 200% ne doit pas altérer la lisibilité (Une autre image qui s'afficherait par exemple à cause de leur proximité dans le _sprite_)


## Nommage des classes

S'assurer de toujours nommer les classes judicieusement ; garder un nom
aussi court que possible, mais aussi long que nécessaire. S'assurer que les
objets soient très vaguement nommés (par exemple `.ui-list`, `.media`) pour permettre une meilleure réutilisation. Le plus dur est toujours de trouver des noms de classes !

### Exemples de suffixes

```css
/* Containers */
-wrapper
-inner
-header
-body
-content
-section
-group
-controls

/* Lists */
-list
-item

/* Titles */
-title
-title

/* Links / buttons */
-btn
-more

/* Datas */
-data
-value

/* Styles */
-default
-brand
-alt
```