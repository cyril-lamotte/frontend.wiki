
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
