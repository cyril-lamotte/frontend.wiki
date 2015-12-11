
# Prévenir du zoom sur les select sur iOS

> I fixed the above problem by increasing the font size. The minimum font size that safari requires to not zoom after clicking on the text is 50px. So we added the following css rule:

```css
select {
  font-size: 16px;
}
```

> 50px d'aprés les recherche, mais 16px fait l'affaire d’après les tests !