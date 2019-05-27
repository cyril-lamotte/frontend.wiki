## Ressources

- [How to manipulate form in d8](https://www.foreach.be/blog/how-manipulate-forms-drupal-8)

## Cas du formulaire de login

Les champs sont accessibles via `element`.

```twig
<form{{ attributes }}>

  {{ element.name }}
  {{ element.pass }}
  {{ element.actions }}

  {{ element.form_build_id }} {# required #}
  {{ element.form_id }} {# required #}

</form>
```

## Checkbox render array

```php
$form['checkbox_name'] = array(
  '#type' => 'checkbox',
  '#title' => 'Label',
);
```

## Envoyer une variable vers twig.

```php
$form['#step_count'] = $this->getNbSteps();
```

```twig
{% if element['#step_count'] == 4 %}
...
```

