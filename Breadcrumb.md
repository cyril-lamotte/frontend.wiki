## HTML

```html
<!--Breadcrumb-->
<ul class="breadcrumb">
	<li><a href="#">Accueil</a></li>
	<li><a href="#">Rubrique</a></li>
	<li><a href="#">Sous-Rubrique</a></li>
	<li><span class="breadcrumb-current">Page courante</span></li>
</ul>
```

## SASS

```scss
/* -----------------------------------------------------------------------------
   Breadcrumb
----------------------------------------------------------------------------- */

.breadcrumb {
  margin: 0 0 1em 0;
  padding: 0;

  li {
    list-style: none;
    display: inline;
    padding: 0;
  }

  a {
    font-weight: bold;

    &:after {
      display: inline;
      content: ' > ';
      font-weight: normal;
    }
  }

}

  .breadcrumb-current {
      font-weight: bold;
  }
```
