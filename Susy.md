
> Les notes ci-dessous concernent le package "susy" en version >= 3.0

## Configuration SASS

```scss
// Susy configuration.
// @link http://oddbird.net/susy/docs/.
@import 'susy';

$susy: (
  'columns': susy-repeat(12),
  'gutters': 0.5,
  'spread': 'narrow',
  'container-spread': 'narrow'
);

$susy--no-gutter: (
  'columns': susy-repeat(12),
  'gutters': 0,
  'spread': 'narrow',
  'container-spread': 'narrow'
);
```

## Gulpfile

Inclure le code de susy directement via gulp et node-sass.

```js
.pipe(sass({
  includePaths: ['node_modules/susy/sass']
}))
```

## Usage

```scss
div {
  width: span(4);
  padding-right: gutter();
}
```