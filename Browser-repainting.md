
> Le `repainting` peut causer des problème de performances.

## Exemple correct
![Better](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/repainting-better.gif)

> Peu de `repaint` même sur les éléments fixes avec la propriété `will-change: transform;` (Firefox implémente automatiquement, mais pas Chrome (18/10/2019))

## Problème de performances
![Bad](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/wiki/img/repainting-bad.gif)

> Beaucoup de `repaint` qui engendrent des lenteurs



## Outils de mesure dans Google Chrome :

![Repainting](https://github.com/cyril-lamotte/frontend/blob/master/wiki/img/repainting-chrome.png)