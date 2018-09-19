## Ressources

- [Vidéo : Intro to vue.js](https://www.vuemastery.com/courses/intro-to-vue-js/vue-instance)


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

## Lier la valeur d'un input à une donnée avec `v-model`

```html
<input type="number" v-model:value="score_limit">
```

## Classe conditionnelle

[Guide : Liaison de Classes HTML](https://fr.vuejs.org/v2/guide/class-and-style.html#Liaison-de-Classes-HTML)

```html
<div v-bind:class="{ active: isActive }"></div>
```

## Evènements

Envoyer un évènement depuis un composant :

```html
this.$emit('event-name');
```