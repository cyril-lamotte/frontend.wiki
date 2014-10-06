### Ancre en haut de page

```html
<a name="top"></a>
```

### Lien en bas de page

```html
<!--Back to top button-->
<div id="back-to-top" class="back-to-top">
  <a href="#top">Haut de page</a>
</div>
```

### CSS

```css
/* -----------------------------------------------------------------------------
   Back to top
----------------------------------------------------------------------------- */

.back-to-top {
  position: fixed;
  bottom: 1em;
  right: 1em;
  z-index: 10;
}

.js .back-to-top {
  opacity: 0;
  -ms-filter:"progid:DXImageTransform.Microsoft.Alpha"(Opacity=0);

  -webkit-transition: 1s;
  -moz-transition: 1s;
  transition: 1s;
}

.js .back-to-top-is-visible {
  opacity: 1;
  -ms-filter:"progid:DXImageTransform.Microsoft.Alpha"(Opacity=100);
}

.back-to-top > a {
  display: block;
  padding: 0.5em;
  text-align: center;
  text-decoration: none;
  color: #fff;
  background-color: #000;
  opacity: 0.70;
  -ms-filter:"progid:DXImageTransform.Microsoft.Alpha"(Opacity=70);

  -webkit-transition: 500ms;
  -moz-transition: 500ms;
  transition: 500ms;
}

.back-to-top > a:hover,
.back-to-top > a:focus,
.back-to-top > a:active {
  opacity: 1;
  -ms-filter:"progid:DXImageTransform.Microsoft.Alpha"(Opacity=100);
}
```

## JavaScript

```js
/* -----------------------------------------------------------------------------
   Back to top
----------------------------------------------------------------------------- */

var backToTop = function() {

  // Display "top button" after scrolling

  $(window).scroll(function () {

    var scrollTop = $(window).scrollTop();
    var $obj = $('#back-to-top');

    if ( scrollTop > 200 ) {
      $obj.addClass('back-to-top-is-visible');
    }
    else {
      $obj.removeClass('back-to-top-is-visible');
    }

  });

}
```