## Le principe

Le _Responsive Design_ est une adaptation de la mise en page selon différents paramètres, la largeur de l'écran est celui le plus couramment utilisé.

![Principe du Responsive Design](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/mockups/responsive-design.png)


## Adaptation de la mise en page

Plus l'écran est petit, plus l'adaptation devra être précise :

> Les limites exprimées en pixel sont appelées des _breakpoints_ (Points de rupture).

### Petits écrans / Tablettes (768px <= Largeur <= 992px)

- La mise en page peut être adaptée selon les cas, en général 2 colonnes maximum.
- Un menu adapté au tactile est créé (action au tap, aucune action au survol).
- La largeur du site s'adapte à toute les dimensions de tablettes.


### Très petits écrans / Smartphones (Largeur < 768px)

- La mise en page passe sur 1 colonne.
- Un menu adapté au tactile est créé (action au tap, aucune action au survol).
- Les textes sont mis à l'échelle si nécessaire.
- Les contenus non-pertinents ou non-essentiels sont masqués.
- La largeur du site s'adapte à toute les dimensions de smartphone.


## Navigation

Il est courant de créer un menu dédié aux mobiles et tablettes.
Si le menu est assez conséquent, il peut être affiché après un _tap_ sur le le bouton (1).

![Principe du Responsive Design](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/mockups/mobile-nav.png)

> La navigation peut être affichée par-dessus le site ou même avec un effet de "poussé".


## En savoir plus

* [[Guidelines Responsive Design]]