## HTML

```html
<!--Breadcrumb-->
<ul class="breadcrumb">
	<li><a href="#">Accueil</a></li>
	<li><a href="#">Rubrique</a></li>
	<li><a href="#">Sous-Rubrique</a></li>
	<li><span class="current">Page courante</span></li>
</ul>
```
## CSS

```css
/* -----------------------------------------------------------------------------
   Breadcrumb
----------------------------------------------------------------------------- */

.breadcrumb {
  margin: 0 0 1em 0;
  padding: 0;
}

  .breadcrumb li {
    list-style: none;
    display: inline;
    padding: 0;
  }

    .breadcrumb .current {
      font-weight: bold;
    }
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

    .current {
      font-weight: bold;
    }
}
```
