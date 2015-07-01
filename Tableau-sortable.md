## Le plugin jQuery UI qui permet de trier/ranger :
https://jqueryui.com/sortable/

> Par défaut il y a des petits bug, mais qui sont corrigeable avec un fix (1er tableau): http://jsfiddle.net/bgrins/tzYbU/

Le code est celui-ci :

```js
// Return a helper with preserved width of cells
var fixHelper = function(e, ui) {
    ui.children().each(function() {
        $(this).width($(this).width());
    });
    return ui;
};

$(".mon-tableau tbody").sortable({
    helper: fixHelper
}).disableSelection();
```