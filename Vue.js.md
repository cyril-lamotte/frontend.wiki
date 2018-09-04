
## Afficher de l'HTML

```html
<span v-html="rawHtml"></span>
```

## Attributs HTML

```html
<div v-bind:id="dynamicId"></div>
```

## Abréviations

```
v-bind:href = :href
v-on:click = @click
```

## Classe conditionnelle

[Guide : Liaison de Classes HTML](https://fr.vuejs.org/v2/guide/class-and-style.html#Liaison-de-Classes-HTML)

```html
<div v-bind:class="{ active: isActive }"></div>
```