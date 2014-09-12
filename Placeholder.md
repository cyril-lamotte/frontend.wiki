[Plugin placeholder de mathiasbynens](https://github.com/mathiasbynens/jquery-placeholder)

```js
$(document).ready(function() {

	// Gérer les Polyfills
	managePolyfills()

}); // /ready
```

```js
/* -----------------------------------------------------------------------------
   Chargement des scripts fallback uniquement en cas de besoin
----------------------------------------------------------------------------- */

var managePolyfills = function () {

	Modernizr.load({
		test: Modernizr.input.placeholder,
		nope: 'assets/js/plugins/jquery.placeholder.js',
		complete : function() {

			// Placeholder
			if( $.fn.placeholder )
				$('input[placeholder], textarea[placeholder]').placeholder();

		}
	});

}
```