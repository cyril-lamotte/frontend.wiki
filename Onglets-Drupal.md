```html
<ul class="tabs primary">
  <li class="active"><a href="#" class="active">Voir</a></li>
  <li><a href="#">Modifier</a></li>
  <li><a href="#">Modifier l'accès</a></li>
  <li><a href="#">Suivi</a></li>
</ul>
```

## SCSS

```scss
/* =============================================================================
   Admin tabs
============================================================================= */

.tabs {
  margin: 1em 0;

  ul {
    margin: 0;
  }

  li {
    display: inline;
    margin: 0 0.1em 0 0;
    padding: 0;
    background: none;
  }

  a:link,
  a:visited {
    background-color: #fff;
    border: 1px solid #ddd;
    padding: 0.2em 0.8em;
    color: #888;
    text-decoration: none;
    border-radius: 3px;
    box-shadow: 0px 0px 3px #888;

    @include hover {
      background: $brand;
      border-color: $brand;
      color: #fff;
      text-decoration: none;
      box-shadow: 0px 0px 3px #024582;
    }
  }
}

```