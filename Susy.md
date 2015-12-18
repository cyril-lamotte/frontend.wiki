## Installer susy

```
gem install susy
```

## Ajouter susy dans le config.rb de compass

```
# Plugins
require 'susy';
```

## Importer susy dans le scss

```scss
@import "susy";
```


## Exemple

```scss
// Susy conf
$susy: (
  columns: 12,
  global-box-sizing: border-box,
  gutters: 1/4,
  last-flow: to
);

.lorem-row {
  @include container;

  .lorem-left {
    @include span(5 of 12);
  }

  .lorem-right {
    @include span(7 of 12 last);
  }
}
```

$override: (gutters: 0);
