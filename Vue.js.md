## Ressources

- [Guide](https://fr.vuejs.org/v2/guide/index.html#Vue-js-qu%E2%80%99est-ce-que-c%E2%80%99est)
- [Vidéo : Intro to vue.js](https://www.vuemastery.com/courses/intro-to-vue-js/vue-instance)
- [Vue Cheat Sheet](http://codepop.com/Vue-Essentials-Cheat-Sheet-Color-Darker.pdf?utm_source=newsletter&utm_medium=email&utm_campaign=a_free_gift_from_vue_mastery&utm_term=2018-09-17)
- [API](https://fr.vuejs.org/v2/api/#Configuration-globale)

- [Score - projet perso avec vue](https://github.com/cyril-lamotte/score)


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