Pour thémer les champs d'upload dans Drupal :

* Ajouter un bouton de le champ puis le thémer
* Masquer l'input initial
* Ajouter le javascript

```php
/**
 * Theme inputs file
 */
function mytheme_file($variables) {
  $element = $variables['element'];
  $element['#attributes']['type'] = 'file';
  element_set_attributes($element, array('id', 'name', 'size'));
  _form_set_class($element, array('form-file'));

  // Add a "fake button" for theming
  $output = sprintf('<button type="button" class="file__button" title="%1$s"><span class="file__text">%1$s</span><span class="file__name"></span></button>', t('Browse'));
  $output .= '<input' . drupal_attributes($element['#attributes']) . ' />';
  return $output;
}
```


```js
/**
 * Add custom events to input file's fake button
 */
app.ui.file = function() {

  var $fakeBtn = $('.form-type-managed-file button.file__button');

  $fakeBtn.on('click', function() {
    $(this).next().trigger('click');
  }).next().change(function() {

    if( $(this)[0].files[0] ) {

      var filename = $(this)[0].files[0].name;
      $(this).prev().find('> .file__name').html( filename );

    }

  });

};
```