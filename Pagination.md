## HTML

```html
<div class="pagination">
<ul>
	<li><a href="#" class="pagination-prev">Précédent</a></li>
	<li><a href="#">1</a></li>
	<li><a href="#">2</a></li>
	<li><a href="#" class="active">3</a></li>
	<li><a href="#">4</a></li>
	<li><a href="#">5</a></li>
	<li><a href="#" class="pagination-next">Suivant</a></li>
</ul>
</div><!--/pagination-->
```

## CSS

```css
/* -----------------------------------------------------------------------------
   Pagination
----------------------------------------------------------------------------- */

.pagination {
  margin: 1em 0 0;
  padding: 0.5em 0;
  background-color: #333;
}
.block-rub-profils .pagination {
  background-color: #ad163e;
}


.pagination ul {
  list-style: none;
  padding: 0;
  margin: 0;
  text-align: center;
}
.pagination li {
  display: inline-block;
}

.pagination a:link,
.pagination a:visited {
  color: #fff;
  font-weight: bold;
  display: block;
  padding: 5px 8px;
  font-size: 1.083em;
}
```