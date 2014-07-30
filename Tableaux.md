## HTML

```html
<table class="table">
	<caption>Thème "defaut"</caption>
	<thead>
		<tr>
			<th>lorem</th>
			<th>ipsum</th>
			<th>facto</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Your work is going to fill a large part of your life, and the only way to be truly satisfied is to do what you believe is great work. And the only way to do great work is to love what you do. If you haven’t found it yet, keep looking. Don’t settle. As with all matters of the heart, you’ll know when you find it. And, like any great relationship, it just gets better and better as the years roll on. So keep looking until you find it. Don’t settle.</td>
			<td>lorem</td>
			<td class="txtright">1 €</td>
		</tr>
		<tr>
			<td>A lot of people in our industry haven't had very diverse experiences. So they don't have enough dots to connect, and they end up with very linear solutions without a broad perspective on the problem.
The broader one's understanding of the human experience, the better design we will have.</td>
			<td>ipsum</td>
			<td class="txtright">10 €</td>
		</tr>
	</tbody>
</table>
```

## Tableaux de données
Un tableau de données accessible répond aux règles suivantes :

* Une balise `<caption>` complétée et pertinente
* Des entêtes codées avec la balise `<th>`
* Les cellules sont reliées aux entêtes avec `scope` pour les tableaux simple ou `id/headers` pour les plus complexes.

## Tableaux de mise en forme
Un tableau de mise en forme accessible répond aux règles suivantes :

* Un attribut _ARIA_ `role="presentation"` est placé sur la balise `<table>`
* Les balises apportant une information sémantique ne sont pas utilisées.
* Le contenu linéarisé doit rester compréhensible : le sens de lecture ne peut être vertical.
