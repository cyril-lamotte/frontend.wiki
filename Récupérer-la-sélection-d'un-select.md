## Vanilla JS

```js
var select = document.getElementById("mySelect");

select.options[select.selectedIndex].text;
select.options[select.selectedIndex].value;
```

## jQuery

```js
$('select').val(); // Get value.
$('select').find('> option:selected').text(); // Get selected text.
```
