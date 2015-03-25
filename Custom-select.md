## Installation

```html
<script src="assets/js/plugins/jquery.customselect.js"></script>
```

> [SCSS](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/assets/scss/style/common/_form-custom-select.scss)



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