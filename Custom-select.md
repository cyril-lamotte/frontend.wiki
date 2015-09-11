## Installation

```html
<script src="assets/js/plugins/jquery.customselect.js"></script>
```

> [SCSS](https://raw.githubusercontent.com/cyril-lamotte/frontend/master/boilerplate/assets/scss/style/form/_form-select.scss)



## Markup

```html
<select [...] class="custom">[...]</select>
```


## JavaScript

```js
$(document).ready(function() {

  // Custom select
  $('select:not([multiple])').customSelect();

});
```