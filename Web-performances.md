## Placer des indicateurs de performance personnalisés

> Ex: Affichage de la première fiche produit.

```
performance.mark('Indicator name');
performance.measure();
```


## Forcer le navigateur à créer un nouveau calque de rendu

> Sur chrome

La propriété `will-change` indique au navigateur qu'une modification devrait avoir lieu. La navigateur décide lui-même de l'optimisation à faire.

En ajoutant la propriété `transform: translateZ(0);`, on force le navigateur à créer un nouveau calque de rendu.

```css
.animated {
  transform: translateZ(0);
  will-change: tranform;
}
```

## Ressources

* [Éviter de lancer un layout](http://gent.ilcore.com/2011/03/how-not-to-trigger-layout-in-webkit.html)
* [Polyfill requestAnimationFrame](https://gist.github.com/paulirish/1579671)
* [[Browser repainting]]