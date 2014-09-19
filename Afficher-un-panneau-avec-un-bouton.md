## HTML

```html
<div class="toggle-panel">
	<button type="button" class="toggle-panel-trigger" data-togglepanel-label-hide="Masquer les options">Afficher les options</button>

	<div class="toggle-panel-panel">
		[HTML]
	</div>

</div><!--toggle-panel-->
```

## Fonction JS

```js
/* -----------------------------------------------------------------------------
   Toggle panel
----------------------------------------------------------------------------- */

var togglePanel = function() {

  $('div.toggle-panel').each(function(i, el) {

    var $widget = $(el);
    var $trigger = $widget.find('button.toggle-panel-trigger');
    var $panel = $widget.find('.toggle-panel-panel');

    var labelHide = $trigger.data('togglepanel-label-hide');
    var labelShow = $trigger.text();

    // ARIA
    $trigger.attr('aria-expanded', false);

    $trigger.click(function (event) {

      event.stopPropagation();

      if( $trigger.attr('aria-expanded') == 'false' )
      {
        $widget.addClass('toggle-panel-active');
        $trigger.attr('aria-expanded', true);
        $trigger.text(labelHide);
      }
      else {
        $widget.removeClass('toggle-panel-active');
        $trigger.attr('aria-expanded', false);
        $trigger.text(labelShow);
      }

    }); // /click

    $panel.click(function (event) {
      event.stopPropagation();
    });


    $('body').click(function (event) {
      $widget.removeClass('toggle-panel-active');
      $trigger.attr('aria-expanded', false);
      $trigger.text(labelShow);
    });

  }); // /each

}

$(document).ready(function() {
  togglePanel();
}); // /ready
```

## CSS

```css
/* -----------------------------------------------------------------------------
   Toggle panel
----------------------------------------------------------------------------- */

.toggle-panel {
  position: relative;
  display: inline-block;
  z-index: 99;
}

  .toggle-panel-trigger {
    display: none;  /* Hidden without JS */
  }

  .js .toggle-panel-trigger {
    display: inline-block;
  }

  .toggle-panel-panel {
    display: inline; /* Shown without JS */
  }

  .js .toggle-panel-panel {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
  }

  .toggle-panel-active .toggle-panel-panel {
    display: block;
  }

```


