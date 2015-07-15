Exemple de boucle `each` :

```scss
@each $network in 'facebook', 'twitter', 'googleplus', 'linkedin' {

  .st_#{$network}_custom {
    background: image-url('share/#{$network}.png') 0 0 no-repeat;
    width: image-width('share/#{$network}.png');
    height: image-height('share/#{$network}.png');
  }

}
```