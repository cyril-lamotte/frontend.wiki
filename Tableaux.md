## Recommandation

> Donner à chaque tableau de données complexe, un résumé et un titre pertinent, identifier clairement les cellules d'en-tête, utiliser un mécanisme pertinent pour lier les cellules de données aux cellules d'en-tête. Pour chaque tableau de mise en forme, veiller à sa bonne linéarisation.


## Tableaux de données
Un tableau de données accessible répond aux règles suivantes :

* Une balise `<caption>` complétée et pertinente
* Des entêtes codées avec la balise `<th>`
* Les cellules sont reliées aux entêtes avec `scope` pour les tableaux simple ou `id/headers` pour les plus complexes.

## Tableaux de mise en forme
Un tableau de mise en forme accessible répond aux règles suivantes :

* Les balises apportant une information sémantique ne sont pas utilisées.
* Le contenu linéarisé doit rester compréhensible : le sens de lecture ne peut être vertical.
