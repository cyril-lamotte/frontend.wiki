```scss
// Define root font-size
html {
  font: #{em($base-font-size, 16px)}/$base-line-height $font;
}
```

```scss
body {
  font-size: 1rem; // 12px
}

p {
  font-size: 1.167rem; // 14px
}
```

> Compatibilité : IE9+ http://caniuse.com/#search=rem