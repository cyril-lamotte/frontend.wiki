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
  @include reset-list;
  margin: 0;

  li {
    display: inline;

    + li:before {
      display: inline;
      content: ' > ';
      font-weight: normal;
    }
  }

  a {
    font-weight: bold;
  }
}

  .breadcrumb-current {
      font-weight: bold;
  }
```
