## JavaScript

```js
var select = document.getElementById("mySelect");

select.options[select.selectedIndex].text;
select.options[select.selectedIndex].value;
```

## jQuery

```js
$('select').val();
```

```js
$('#lang-switcher').change(function() {

  switch( $(this).val() ) {
    case 'en' : window.location = 'media-nav-en.html'; break;
    case 'es' : window.location = 'media-nav-es.html'; break;
    default: window.location = 'media-nav.html';
  }

});
```