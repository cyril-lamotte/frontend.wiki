> Privilégier un style CSS standard sur le `<select>` plutôt que ce plugin, sauf si c'est "nécessaire" pour IE.

## Installation

```html
<script src="js/jquery.customselect.js"></script>
```

> [SCSS](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/tools/SASS/scss/components/form/_form-select.scss)



## JavaScript

```js
$(document).ready(function() {

  // Custom select
  $('select:not([multiple])').customSelect();

});
```