Positionner un élément par rapport à un autre

> [Github jQuery UI - position.js](https://github.com/components/jqueryui/tree/master/ui/minified)

> Voir la [Documentation complète](http://api.jqueryui.com/position/)

## Exemple d'utilisation

```js
$('#tooltip' ).position({
  of: $('.link'),
  my: 'left top',
  at: 'left bottom',
  collision : 'flip',
  within : '.wrapper'
});
```

## Paramètres

Paramètre     | Description
--------------|------
**of**        | Élément par rapport auquel se positionner
**my**        | Alignement de l'élément à positionner
**at**        | Alignement par rapport au "of"
**collision** | Permettre le "flip" si l'élément positionné dépasse de la fenêtre ou d'un div défini dans _within_
**within**    | Par défaut `window`, permet de spécifier un cadre (utile pour collision)


## Exemple

```html
<a href="#" class="pop-trigger" data-target="options-colonnes">Afficher / Cacher des colonnes</a>

<div class="pop" id="options-colonnes">
	XXXX
</div>
```

```js
function pop() {

	$('.pop').hide();
	$('.pop-trigger').click(function(event) {

		event.preventDefault();
		event.stopPropagation();

		var target = $(this).data('target');

		$('#'+ target)
			.toggle()
			.position({
				of: $(this),
				my: 'left top',
				at: 'left bottom'
			});

	});

	$('.pop').click(function(event) {
		event.stopPropagation();
	});

	$('body').click(function() {
		$('.pop').hide();
	});

}
```