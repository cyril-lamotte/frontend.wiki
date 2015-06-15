
### Un tableau complexe est lié à un résumé

> Un tableau complexe contient des en-têtes qui ne sont pas répartis uniquement sur la première ligne et/ou la première colonne de la grille ou dont la portée n'est pas valable pour l'ensemble de la colonne ou de la ligne.

Le résumé (Un passage de texte) peut être lié avec `aria-describedby`.

```html
<p id="table-summary-1">Lorem ipsum</p>

<table [...] aria-describedby="table-summary-1">[...]</table>
```
### Un tableau possède une légende

Elle est fournie pas la balise `<caption>`.


### Les cellules sont liées à leur(s) entête(s)

> La balise `<th>` est utilisée pour les entêtes.
> L'attribut scope="row|col" est présent si l'entête s'applique sur toute la ligne/colonne.
> Sinon l'entête possède un attribut `id` unique.
> Les cellules associées à plusieurs entêtes possèdent un attribut `headers` contenant la liste des `id` des entêtes associées.
