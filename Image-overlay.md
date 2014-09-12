```scss
/* -----------------------------------------------------------------------------
   Overlay
----------------------------------------------------------------------------- */

.img-overlay {
  position: relative;

  a {
    display: block;
  }

  img {
    display: block;
  }
}

  %overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background-color: rgba(#000, 0.80);
    color: #fff;
    padding: 1em 2em;

    .no-rgba & {
      background: transparent;
      -ms-filter: "progid:DXImageTransform.Microsoft.gradient(startColorstr=#CC000000,endColorstr=#CC000000)"; // IE8
          filter: progid:DXImageTransform.Microsoft.gradient(startColorstr=#CC000000,endColorstr=#CC000000); // IE6 & 7
            zoom: 1;
    }
  }
```
