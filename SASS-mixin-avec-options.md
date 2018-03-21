


```scss

// Grid.
//
// Ex:
// @include layout((
//   'col-count': 3,
//   'margin': 3%
//  )...);
@mixin layout($col-count: 2, $margin: 0, $wrap: nowrap) {
  display: flex;
  flex-flow: row $wrap;
  justify-content: space-between;
  align-items: flex-start;
  align-content: flex-start;

  > div {
    flex-basis: 100% / $col-count - $margin;
  }

}
```


Les options peuvent être utilisées en `map`.

```scss
.view-content {

  @include layout((
    'col-count': 3,
    'margin': 5%,
    'wrap': wrap
  )...);

}
```