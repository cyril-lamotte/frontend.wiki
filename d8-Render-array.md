## Add custom HTML to a form

```php
$form['action_button'] = [
  '#theme' => 'action_button',
  '#block_class' => 'form',
  '#label' => t("Modifier mes informations"),
  '#action' => 'enable-fields',
  '#weight' => -98,
];
```

```twig
<div class="action {{ block_class }}__action">
  <button type="button" class="action__button action__button--{{ action|clean_class }}" id="action--{{ action|clean_id }}"><span>{{ label }}</span></button>
</div>
```
