:soon: Faire un plugin

```html
<button id="pop-trigger" data-pop-panel="pop-panel-alerts">

<div id="pop-panel-alerts" class="pop-panel">
</div><!--/pop-panel-->
```

```js
var popPanel = function(options) {

  // Default options
  var o = {
    prefix : 'pop-panel-',
    trigger: $('#pop-panel-trigger'),
    closeTrigger: null,
    idPopTitle: null,
    position:    {
      my: 'center top',
      at: 'center bottom',
      collision : 'flip'
    }
  };


  // Merge with user's options
  if(options) {$.extend(true, o, options);}

  // Get target
  o.pop = $('#'+ o.trigger.data('pop-panel'));
  o.pop
    .attr('aria-hidden', 'true')
    .attr('tabindex', '-1');

  o.position.of = o.trigger;
  o.focusableElements = o.pop.find('a, button, input');

  // Add class on target

  if( o.idPopTitle === null )
  {
    o.idPopTitle = o.trigger.attr('id');
  }

  o.pop
    .addClass( o.prefix +'-is-closed' )
    .attr('role', 'region')
    .attr('aria-labelledby', o.idPopTitle);

  o.trigger.attr('aria-expanded', false);
  o.trigger.attr('aria-controls', o.trigger.data('pop-panel') );

  o.trigger.click(function (event) {

    event.stopPropagation();

    if( $(this).hasClass( o.prefix +'-is-active' ) )
    {
      // Close
      o.trigger
        .removeClass( o.prefix +'-is-active' )
        .attr('aria-expanded', false);

      o.pop
        .addClass( o.prefix +'-is-closed' )
        .removeClass( o.prefix +'-is-opened')
        .attr('aria-hidden', 'true');
    }
    else {

      // Close all
      $('.pop-panel')
        .addClass( o.prefix +'-is-closed' )
        .removeClass( o.prefix +'-is-opened')
        .attr('aria-hidden', 'true')
        .prev()
          .removeClass( o.prefix +'-is-active' )
          .attr('aria-expanded', false);

      // Open
      o.trigger
        .addClass( o.prefix +'-is-active' )
        .attr('aria-expanded', true);

      // Move focus
      o.pop
        .removeClass( o.prefix +'-is-closed')
        .addClass( o.prefix +'-is-opened')
        .position(o.position)
        .attr('aria-hidden', 'false')
        .attr('tabindex', '0')
        .focus();
    }

  });


  o.pop.find(o.closeTrigger).click(function (event) {

    o.trigger
      .removeClass( o.prefix +'-is-active' )
      .attr('aria-expanded', false)
      .focus();

    o.pop
      .addClass( o.prefix +'-is-closed' )
      .removeClass( o.prefix +'-is-opened')
      .attr('aria-hidden', 'true');

  });


  // Keys managment
  o.pop.keydown(function(event) {

    // ESC
    if (event.keyCode == 27) {
      o.trigger
        .removeClass( o.prefix +'-is-active' )
        .attr('aria-expanded', false)
        .focus();

      o.pop
        .addClass( o.prefix +'-is-closed' )
        .removeClass( o.prefix +'-is-opened')
        .attr('aria-hidden', 'true');

    }



  });


  o.focusableElements.last().keydown(function(event) {

    // TAB
    if (event.keyCode == 9) {

      o.trigger
        .removeClass( o.prefix +'-is-active' )
        .attr('aria-expanded', false);

      o.pop
        .addClass( o.prefix +'-is-closed' )
        .removeClass( o.prefix +'-is-opened')
        .attr('aria-hidden', 'true');

    }

  });






  // Stop propagation (avoid <body>'s behavior)
  o.pop.click(function (event) {
    event.stopPropagation();
  });


  // Close nav on clic outside
  $('body').click(function(event) {

    o.trigger
      .removeClass( o.prefix +'-is-active' )
      .attr('aria-expanded', false);

    o.pop
      .addClass( o.prefix +'-is-closed' )
      .removeClass( o.prefix +'-is-opened')
      .attr('aria-hidden', 'true');

  });

};
```


```js
// Pop
popPanel({
  trigger: $('#pop-trigger'),
  closeTrigger: '.close-trigger',
  position: {
    my: 'right top',
    at: 'right bottom',
    collision: 'window',
    within : '.wrapper'
  }
});
```