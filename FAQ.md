<h2>Questions / Réponses</h2>

<h3>Pourquoi la police de la maquette HTML est différente de la maquette graphique ?</h3>

La police utilisée est _police poid taille_ , elle est identique au PSD.
Un anti-crénelage des polices, qui donne un aspect différent (lissé), est appliqué sur les maquettes graphiques par **Photoshop**, c'est juste un réglage sur le logiciel mais cet effet n'est pas reproductible dans un navigateur.

Le rendu des polices dans le navigateur est le fruit de multiple facteurs :
* Type et version du système d'exploitation
* Paramétrage du système d'exploitation
* Navigateur

<h4>Navigateurs/Systèmes à tester pour couvrir la majorité des rendus de polices possibles.</h4>

* FF3.6
* IE6 + WinXP (GDI)
* IE8 + WinXP (Cleartype)
* IE9 + Win7 (DirectDraw + Cleartype)
* Mac

<h4>Page de test de police</h4>
* [webfontspecimen](http://webfontspecimen.com/ )
