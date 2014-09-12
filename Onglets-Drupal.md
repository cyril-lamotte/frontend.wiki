```html
<ul class="tabs primary">
  <li class="active"><a href="#" class="active">Voir</a></li>
  <li><a href="#">Modifier</a></li>
  <li><a href="#">Modifier l'accès</a></li>
  <li><a href="#">Suivi</a></li>
</ul>
```

## CSS

```css
/* -----------------------------------------------------------------------------
   DRUPAL : admin tabs
----------------------------------------------------------------------------- */

.tabs {
  margin: 1em 0;
}

  .tabs ul {
    margin: 0;
  }

    .tabs li {
      display: inline;
      margin: 0 0.1em 0 0;
      padding: 0;
      background: none;
    }

      .tabs li a:link,
      .tabs li a:visited {
        background-color: #fff;
        border: 1px solid #ddd;
        padding: 0.2em 0.8em;
        color: #888;
        text-decoration: none;
        border-radius: 3px;
        box-shadow: 0px 0px 3px #888;
      }

      .tabs li a:hover,
      .tabs li.active a:focus,
      .tabs li.active a:active {
        background: #555;
        border-color: #86BFF1;
        color: #fff;
        text-decoration: none;

        -webkit-box-shadow: 0px 0px 3px #024582;
           -moz-box-shadow: 0px 0px 3px #024582;
                box-shadow: 0px 0px 3px #024582;
      }
```