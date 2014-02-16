## Compatibilité

* Pour une compatibilité avec IE, le curseur doit être au format cur.
* Pour IE, le fichier cur doit intégrer le hotspot (zone de clic). Il est par défaut en haut à gauche. (Modifiable avec "RWCursorEditor":http://www.rw-designer.com/cursor-maker)
* Les autres navigateurs ignore le hotspot intégré, il faut ajouter les paramètre x y dans la propriété cursor.
* Pour IE, l'url est relative à la page (ou absolue), pour les autres l'url est relative au CSS.

<pre><code>.foo { cursor: url('../img/home/move.cur') 10 10, move; }
.ie .foo { cursor: url('img/home/move.cur'), move; }
</code></pre>

