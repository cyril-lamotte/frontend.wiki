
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
/**
 * Toggle side panel for mobile navigation
 * @param {object} options - Settings
 * @param {string} options.prefix='sliding-panel-' - Classes prefix
 * @param {int} options.duration=300 - Slide effect duration
 * @param {object} options.trigger=$('#sliding-panel-trigger') - Trigger's jQuery object
 * @param {object} options.panel=$('.sliding-panel') - Panel's jQuery object
 * @param {object} options.wrapper=$('.wrapper') - Site wrapper's jQuery object
 * @param {bool} options.overlay=false - If true, adds an overlay when panel is opened
 * @param {string} options.position='right' - Position of the panel
 * @param {bool} options.wrapperSlide=true - If true, wrapper will slide too
 */
var slidingPanel = function(options) {

  // Default options
  var o = {
    prefix :     'sliding-panel-',
    duration :   300,
    trigger:     $('#sliding-panel-trigger'),
    panel:       $('.sliding-panel'),
    wrapper:     $('.wrapper'),
    overlay:     false,
    position:    'right',
    wrapperSlide: true
  };


  // Merge with user's options
  if(options) {$.extend(o, options);}


  // Add class on wrapper
  o.wrapper.addClass( o.prefix +'-wrapper' );
  o.focusableElements = o.panel.find('a, button, input');

  o.trigger
    .attr('aria-expanded', false)
    .attr('aria-controls', o.panel.attr('id') );

  o.panel
    .attr('tabindex', '0')
    .attr('aria-hidden', true)
    .attr('role', 'region')
    .attr('aria-labelledby', o.trigger.attr('id'));


  // Create overlay
  if( o.overlay )
  {
    $('body').append('<div id="'+ o.prefix +'-overlay" class="'+ o.prefix +'-overlay"></div>');

    $('#'+ o.prefix +'-overlay').bind('touchstart', function(event) {
      event.preventDefault();
      closeNav();
    });

  }


  o.trigger.click(function (event) {

    event.stopPropagation();

    // Close panel on click on active trigger
    if( $(this).hasClass(o.prefix +'-trigger-active') )
    {
      closeNav();
      return;
    }


    $(this).addClass(o.prefix +'-trigger-active')
      .attr('aria-expanded', true);

    $('body').addClass(o.prefix +'-expanded');


    // Get panel width
    o.panelOffset = parseInt(o.panel.css('width'), 10);

    // Slide panel
    o.cssPanelPositionOpened = { right: 0 };
    o.cssPanelPositionClosed = { right: -o.panelOffset };

    if(o.position == 'left') {
      o.cssPanelPositionOpened = { left: 0 };
      o.cssPanelPositionClosed = { left: -o.panelOffset };
    }

    o.panel
      .animate( o.cssPanelPositionOpened, o.duration, function() {

        o.panel.focus();

      })
      .addClass(o.prefix +'-is-expanded')
      .attr('aria-hidden', 'false');



    // Slide site
    if( o.wrapperSlide ) {

      o.cssWrapperPositionOpened = { right: o.panelOffset };
      o.cssWrapperPositionClosed = { right: 0 };

      if(o.position == 'left') {
        o.cssWrapperPositionOpened = { left: o.panelOffset };
        o.cssWrapperPositionClosed = { left: 0 };
      }

      o.wrapper.animate( o.cssWrapperPositionOpened, o.duration);
    }

  });



  // Keys managment
  o.panel.keydown(function(event) {

    // ESC
    if (event.keyCode == 27) {
      closeNav();
    }



  });


  o.focusableElements.last().keydown(function(event) {

    // TAB
    if (event.keyCode == 9) {
      closeNav();
    }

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

    o.trigger
      .removeClass(o.prefix +'-trigger-active')
      .attr('aria-expanded', false)
      .focus();


    // Slide Menu
    o.panel
      .animate( o.cssPanelPositionClosed, o.duration, function() {

        o.panel.removeClass(o.prefix +'-is-expanded');
        o.panel.attr('aria-hidden', 'true');

      });



    // Slide Site
    if( o.wrapperSlide ) {

      o.wrapper.animate( o.cssWrapperPositionClosed, o.duration, function() {
        $('body').removeClass(o.prefix +'-expanded');
      });

    }

  };


  $(window).bind('orientationchange', function() {
    closeNav();
  });


  // Hide panel on desktop while resizing
  $(window).resize(function() {

    if( Modernizr.mq('only screen and (min-width: 992px)') ) {
      closeNav();
    }
  });

};
```

```js
// Sliding Panel
slidingPanel();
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
    width: 170px !important; // = panelOffset setting * 1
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