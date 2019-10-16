## Ressources

- https://tink.uk/using-the-aria-current-attribute/
- [Design patterns](https://www.w3.org/TR/wai-aria-practices/#aria_ex)

## Zones de page

* La zone d'en-tête de la page possède un rôle ARIA `banner`
* Le menu de navigation principal possède un rôle ARIA `navigation`
* La zone de contenu principal possède un rôle ARIA `main`
* La zone de pied de page possède un rôle ARIA `contentinfo`
* Le moteur de recherche sur le site possède un rôle ARIA `search`
* [Danger! ARIA tabs](http://simplyaccessible.com/article/danger-aria-tabs/)


## Simuler un titre `<hx>`

```html
<div role="heading" aria-level="2">Lorem ipsum</div>
```

## Texte descriptif

Avec `aria-describedby`, le lecteur d'écran indiquera le contenu du label puis, le contenu du paragraphe.
L'attribut peut contenir plusieurs `id`.

```html
<label for="password">Mot de passe</label>
<input type="password" id="password" aria-describedby="hint"  …>

<p id="hint">Your password must be at least 10 characters in length. It must contain a mixture of upper and lower case letters, numbers and punctuation marks.</p>
```

> Source : http://www.paciellogroup.com/blog/2014/12/using-aria-describedby-to-provide-helpful-form-hints/


## Labelliser un élément

```html
<button type="button" aria-label="Fermer">X</button>
```

## Progressive ARIA

En cas de dépendance à JavaScript, les attributs ARIA devraient être insérés via JavaScript également.

```html
<a href="#disclosure" class="button" role="button">Additional information</a>
```

Dans ce cas, une bonne implémentation serait de gérer la touche `ESPACE` sur le lien pour simuler le comportement d'un bouton. En cas d'absence de JavaScript, il faudrait que le rôle ne soit plus présent dans le code HTML.