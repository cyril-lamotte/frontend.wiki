## Le principe

Le _Responsive Design_ est une adaptation de la mise en page selon différents paramètres. La largeur de l'écran est celui le plus couramment utilisé.

![Principe du Responsive Design](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/mockups/responsive-design.png)


## Adaptation de la mise en page

Plus l'écran est petit, plus l'adaptation devra être précise :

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

> Les limites exprimées en pixel sont appelées des _breakpoints_ (Points de rupture).


## Navigation

Il est courant de créer un menu dédié aux mobiles et tablettes.
Si le menu est assez conséquent, il peut être affiché après un _tap_ sur le le bouton (1).

![Principe du Responsive Design](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/mockups/mobile-nav.png)

> La navigation peut être affichée par-dessus le site ou même avec un effet de "poussé".


## Clic et survol : 1 seule action

Il ne faut pas appliquer d'actions différentes au clic et au survol pour pouvoir gérer le tactile. Il n'est pas possible de déterminer de façon fiable si un appareil est tactile ou pas (ordinateur grand écran tactile, ou petite fenêtre de navigateur sur un ordinateur de bureau) .

_Ex: Un lien avec une action au clic ET une bulle au survol est une mauvaise idée. Mieux vaut apporter l'information de la bulle directement dans la page. Un utilisateur de tablette pourrait ne pas voir le contenu de la bulle selon son appareil._


> Toutes les versions (du plus petit au plus grand écran) devraient suivre ce principe et être **optimisées pour le tactile** car toutes les tailles d'écrans sont potentiellement tactiles aujourd'hui.


## Compatibilité

Tous les navigateurs modernes sont compatibles. Pour Internet Explorer, le _RWD_ est compatible à partir d'_IE9_ (http://caniuse.com/#feat=css-mediaqueries).

> Pour les anciennes versions d'IE, on applique une largeur minimum `min-width` sur le container du site pour éviter le redimensionnement.

## En savoir plus

* [[Guidelines Responsive Design]]