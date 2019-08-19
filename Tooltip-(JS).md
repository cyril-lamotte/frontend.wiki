```js
/**
 * Enable tooltips.
 */
Drupal.behaviors.tooltip = {
  attach: function (context, settings) {

    $('.tooltip', context).once('tooltip').on('click', function(event) {

      var $tooltip = $(this);

      // Disable other occurences.
      $('.tooltip').not($tooltip).removeClass('tooltip--is-visible');

      // Invert current state.
      $tooltip.toggleClass('tooltip--is-visible');

      event.stopPropagation();
    });

    $('body', context).once('tooltip').on('click', function() {
      $('.tooltip').removeClass('tooltip--is-visible');
    });

  },

};
```