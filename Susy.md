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
// Global object
$susy: (
  columns: 12,
  global-box-sizing: border-box,
  gutters: 1/4,
  last-flow: from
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
