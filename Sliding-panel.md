
## HTML

```html
<button type="button" id="sliding-panel-trigger">Menu</button>
```

```html
<div class="sliding-panel">
</div><!--/sliding-panel-->
```
## JavaScript

```js

/* -----------------------------------------------------------------------------
   slidingPanel
----------------------------------------------------------------------------- */

var slidingPanel = function(options) {

  // Default options
  var o = {
    prefix :     'sliding-panel-',
    duration :   300,
    panelOffset: 250,
    trigger:     $('#sliding-panel-trigger'),
    panel:       $('.sliding-panel'),
    wrapper:     $('#wrapper')
  };


  // Merge with user's options
  if(options) {$.extend(o, options);}


  // Add class on wrapper
  o.wrapper.addClass( o.prefix +'-wrapper' );

  // Create overlay
  $('body').append('<div id="'+ o.prefix +'-overlay" class="'+ o.prefix +'-overlay"></div>');

  $('#'+ o.prefix +'-overlay').bind('touchstart', function(event) {
    event.preventDefault();
    closeNav();
  });

  o.trigger.click(function (event) {

    event.stopPropagation();

    // Close panel on click on active trigger
    if( $(this).hasClass(o.prefix +'-trigger-active') )
    {
      closeNav();
      return;
    }


    $(this).addClass(o.prefix +'-trigger-active');
    $('body').addClass(o.prefix +'-expanded');

    // Slide panel
    console.log('test');
    o.panel.animate( { marginRight: 0 }, o.duration);

    // Slide site
    o.wrapper.animate( { right: o.panelOffset }, o.duration);

  });


  // Stop propagation (avoid <body>'s behavior)
  o.panel.click(function (event) {
    event.stopPropagation();
  });


  // Close nav on clic outside
  $('body').click(function(event) {
    closeNav();
  });


  var closeNav = function() {

    if( ! o.trigger.hasClass(o.prefix +'-trigger-active') )
      return;

    o.trigger.removeClass(o.prefix +'-trigger-active');

    // Menu offset
    o.panel.animate( { marginRight: -o.panelOffset }, o.duration);

    // Site offset
    o.wrapper.animate( { right: 0 }, o.duration, function() {
      $('body').removeClass(o.prefix +'-expanded');
    });

  };


  $(window).bind('orientationchange', function() {
    closeNav();
  });


  $(window).resize(function() {

    if( Modernizr.mq('only screen and (min-width: 992px)') ) {
      closeNav();
    }
  });

};
```

```js
// Sliding Panel
slidingPanel({
  wrapper: $('#pagecontent'),
  panelOffset: 170,
});
```

```css
/* -----------------------------------------------------------------------------
   Sliding panel : Core
----------------------------------------------------------------------------- */

.sliding-panel--wrapper {
  position: relative;

  .sliding-panel--expanded & {
    left: auto !important;
  }
}

@include mq-until( $breakpoint-sm ) {

  .sliding-panel {
    position: fixed;
    top: 0;
    bottom: 0;
    padding: 0;
    width: 170px !important; // = panelOffset setting * -1
    z-index: 9999;
    overflow: auto;

    // Right panel
    right: 0;
    margin-right: -170px; // = panelOffset setting * -1

    // Left panel
    //left: 0;
    //margin-left: -170px; // = panelOffset setting * -1
  }

}


.sliding-panel--overlay {
  display: none;
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  background: rgba(0, 0, 0, 0.8);
  z-index: 9998;

  .sliding-panel--expanded & {
    display: block;
  }
}


/* -----------------------------------------------------------------------------
   Sliding panel : Theme
----------------------------------------------------------------------------- */

```