## Installation

```html
<script src="assets/js/plugins/jquery.customselect.js"></script>
```

```html
<select [...] class="custom">[...]</select>
```

> SCSS : _form-custom-select.scss



## Markup

```html
<div class="flexslider">
  <div class="slides">
    <div class="slide">
      [...]
    </div>
    <div class="slide">
      [...]
    </div>
  </div>
</div>
```

> Des `div` aussi peuvent être utilisés à la place d'un `ul li`


## JavaScript

```js
$(document).ready(function() {

  // Custom select
  $('select.custom').customSelect();

});
```