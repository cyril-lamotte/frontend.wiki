> Ou "liens d'évitement"

Ils permettent d'accéder rapidement à une zone de contenu et **évitent potentiellement un grand nombre de tabulations** (les menus en général). Les utilisateurs ne pouvant pas utiliser de souris bénéficient de cette technique.


## HTML

> Balisage à insérer au début du code HTML dans le `<body>`.

```html
<!--Skip links-->
<nav id="skip-links" class="skip-links" role="navigation">
  <ul>
    <li><a href="#a_nav">Aller au menu</a></li>
    <li><a href="#a_content">Aller au contenu principal</a></li>
    <li><a href="#a_search">Aller à la recherche</a></li>
  </ul>
</nav>
```

## Javascript (vanilla)

```js
/**
 * Shows skiplinks on focus and add an outline on the targeted element.
 */
app.skipLinks = function() {

  var target_class = 'skip-links__target';
  var $links = document.querySelectorAll('#skip-links a');

  [].forEach.call($links, function(link) {

    link.addEventListener('focus', function() {
      document.querySelector(this.hash).classList.add(target_class);
    });

    link.addEventListener('blur', function() {
      document.querySelector(this.hash).classList.remove(target_class);
    });

  });

};
```

```js
// Skip links.
app.skipLinks();
```

## SASS

```scss
.skip-links {
  position: absolute;
  top: -50px;
  left: 10px;
  z-index: 2;
  height: 0;

  li {
    display: inline;
    background: none;
    padding: 0;
    margin-right: 0.5em;
  }

  a {
    position: absolute;
    top: 0;
    left: 0;
    background-color: #000;
    color: #fff;
    padding: 0.5em;
    white-space: nowrap;
    transition: all 300ms;
    text-decoration: none;
    font-size: 1.6rem;

    @include focus {
      top: 60px;
    }
  }
}

// Highlight skip links targets.
.skip-links__target {
  outline: 2px dashed #f00;
  overflow: hidden;
}
```

## Sont-ils obligatoires ?

Leur présence est obligatoire, cependant, ils peuvent ne pas être affichés par défaut, l'essentiel étant qu'ils apparaissent au moment de la première tabulation. Toutefois, il est préférable de les laisser affichés car ils peuvent être utiles aux malvoyants.

## Bonne pratique

A la tabulation sur les liens d'évitement, mettre en évidence la zone de destination

## Exemples

* Apparition à la tabulation : [BBC.co.uk](http://www.bbc.co.uk)
* Mise en avant des zones : [eafra.eu](http://eafra.eu)
