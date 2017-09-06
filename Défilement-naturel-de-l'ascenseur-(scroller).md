Plugin custom scroller : http://manos.malihu.gr/jquery-custom-content-scroller/

> Effet naturel de défilement (avec inertie)

```css
.overflow {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

## Custom scroll

> Note: Attention, `-webkit-overflow-scrolling: touch;` sur un parent provoque l'annulation du style.

```css
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background-color: #dadada;
  border-radius: 0;
}

::-webkit-scrollbar-thumb {
  color: #fff;
  background-color: #aaa;
  border-radius: 0;
}
```
