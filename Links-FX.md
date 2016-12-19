## FX

* https://tympanus.net/Development/InlineAnchorStyles/
* http://tympanus.net/Development/LineMenuStyles/


## Underline FX

```scss
/// Cool links underline FX
///
/// @param {Color} $color - Underline color
///
/// @example scss - Usage
/// a {
///   @include underlineFX(#000);
/// }
@mixin underlineFX($color: #fff) {
  position: relative;

  &:before {
    content: '';
    position: absolute;
    bottom: 0;
    left: 100%;
    right: 100%;
    height: 1px;
    background: $color;
    transition: all 300ms;
  }

  @include hover {
    text-decoration: none;

    &:before {
      right: 0;
      left: 0;
    }

  }

}
```