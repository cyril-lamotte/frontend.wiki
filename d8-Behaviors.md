## Squelette

```js
(function ($, Drupal) {

  Drupal.behaviors.behavior_name = {
    attach: function (context, settings) {
      // Code.
    },

  };

})(jQuery, Drupal);
```

## Tester le context pour éviter les appels multiple.

```js
if (context == $('.class')[0]) {
  // Code.
}
```

## N'exécuter un script qu'une seule fois

```js
$('.class', context).once('behavior_name').on('click', function() {
  // Code.
}
```