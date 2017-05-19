> Privilégier un style CSS standard sur le `<select>` plutôt que ce plugin, sauf si c'est "nécessaire" pour IE.

## Installation

```html
<script src="js/jquery.customselect.js"></script>
```

> [SCSS](https://github.com/cyril-lamotte/base/blob/master/sources/scss/theme/__components/forms/_form-select-custom.scss)



## JavaScript

```js
$(document).ready(function() {

  // Custom select
  $('select:not([multiple])').customSelect();

});
```