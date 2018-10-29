
> jQuery est un outil très pratique mais il peut être très lourd pour des besoins simples.

> On utilise alors [Vanilla JS](http://vanilla-js.com/)

# Tips pour se passer de jQuery

## ClassList (IE10+)

```js
// Test a class
if (this.classList.contains('bad')) {}
```

```js
// Remove Class
el.classList.remove('bad');
```

```js
// Add Class
el.classList.add('good');
```


## Events

```js
var $links = document.querySelectorAll('#my-div a');

[].forEach.call($links, function(link) {

  link.addEventListener('focus', function() {
    document.querySelector(this.hash).classList.add(target_class);
  });

  link.addEventListener('blur', function() {
    document.querySelector(this.hash).classList.remove(target_class);
  });

});
```

