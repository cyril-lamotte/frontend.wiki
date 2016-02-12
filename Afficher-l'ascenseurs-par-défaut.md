> Affiche par défaut l'ascenseur (sans poser le doigt)

```css
.overflow {
  overflow: auto;

  &::-webkit-scrollbar {
    -webkit-appearance: none;
  }

  &::-webkit-scrollbar:vertical {
    width: 5px;
  }

  &::-webkit-scrollbar:horizontal {
    height: 5px;
  }

  &::-webkit-scrollbar-thumb {
    background-color: rgba(0, 0, 0, .2);
    border-radius: 5px;
    border: 1px solid #ffffff;
  }

  &::-webkit-scrollbar-track {
    border-radius: 10px;
    background-color: #ffffff;
  }

}
```

> Effet naturel de défillement

```css
.overflow {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```