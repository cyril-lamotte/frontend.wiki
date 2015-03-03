## CSS

* [[Checkbox & Radio CSS]]
* [[iPad - Styles des champs]]


## Formulaire de connexion

```html
<div class="form-sign-in">
	<form action="#" method="post">

		<div class="form-row">
			<label for="login">Identifiant</label>
			<input type="text" value="" name="login" id="login" aria-required="true" />
		</div>

		<div class="form-row">
			<label for="pwd">Mot de passe</label>
			<input type="password" value="" name="pwd" id="pwd" aria-required="true" />
		</div>

		<div class="form-row">
			<input type="checkbox" name="remember-me" id="remember-me" />
			<label for="remember-me" class="label-inline">Se souvenir de moi</label>
		</div>

		<div class="form-row">
			<a href="#" class="forgot-pwd">Mot de passe oublié ?</a>
		</div>

		<div class="btn-group">
			<a href="#">S'inscrire</a>
			<input type="submit" class="btn" value="Se connecter" />
		</div>

	</form>
</div><!--/form-sign-in-->
```

***

## Formulaire de recherche

```html
<div class="form-search" role="search">
  <form action="#" method="post">

    <div class="form-row">
      <label for="search">Rechercher</label>
      <input type="text" name="search" id="search" placeholder="Mots-clés" value="" />
      <input type="submit" class="btn" title="Lancer la recherche" value="Ok" />
    </div>

  </form>
</div><!--/form-search-->
```


***

## Types de champs

### Text

```html
<label for="fname-text">Zone de texte</label>
<input type="text" value="" name="fname-text" id="fname-text" placeholder="Aide à la saisie" />
```


### Mention &laquo;&nbsp;Champs obligatoires&nbsp;&raquo;

```html
<p class="required-mention"><img src=”asterisk.png” alt="required">Champ obligatoire</p>
```

Indiquer les champs obligatoire avec une image plutôt qu'une astérisque, car la plupart des lecteurs d'écrans l'ignore ([Source dboudreau.tumblr.com](http://dboudreau.tumblr.com/post/80455015929/indicate-required-form-controls-using-image-indicators))

> ARIA : Ajouter `aria-required="true"` sur la zone de saisie.


### Textarea

```html
<label for="fname-ta">Message</label>
<textarea id="fname-ta" name="fname-ta" cols="50" rows="5" placeholder="Aide à la saisie"></textarea>
```

### Select

```html
<label for="fname-select">Liste déroulante</label>
<select name="fname-select" id="fname-select">
	<option value="o1">Option 1</option>
	<option value="o2">Option 2</option>
	<option value="o3">Option 3</option>
</select>
```

### File

```html
<label for="fname-file">Sélection de fichier</label>
<input type="file" id="fname-file" name="fname-file" />
```

### Radio

```html
<fieldset class="form-options">
	<legend>Options &ndash; Radios</legend>

	<div class="options-row">
		<input type="radio" value="" name="rad" id="rad-1" />
		<label for="rad-1">Radio 1</label>

		<input type="radio" value="" name="rad" id="rad-2" />
		<label for="rad-2">Radio 2</label>
	</div>

</fieldset>
```

### Checkbox

```html
<fieldset class="form-options">
  <legend>Options &ndash; Cases à cocher</legend>

  <div class="options-row">
    <input type="checkbox" value="" name="cb-1" id="cb-1" />
    <label for="cb-1">Option 1</label>
  </div>

  <div class="options-row">
    <input type="checkbox" value="" name="cb-2" id="cb-2" />
    <label for="cb-2">option 2</label>
  </div>

</fieldset>
```

### Date

```html
<fieldset class="form-options">
  <legend>Date</legend>

	<span class="label label-inline">Date</span>
	<label for="fname-date-dd" class="is-hidden">Jour</label>
	<select name="fname-date-dd" id="fname-date-dd">
		<option value="1">01</option>
		<option value="2">02</option>
		<option value="3">03</option>
		<option value="4">04</option>
		<option value="5">05</option>
		<option value="6">06</option>
		<option value="7">07</option>
		<option value="8">08</option>
		<option value="9">09</option>
		<option value="10">10</option>
		<option value="11">11</option>
		<option value="12">12</option>
		<option value="13">13</option>
		<option value="14">14</option>
		<option value="15">15</option>
		<option value="16">16</option>
		<option value="17">17</option>
		<option value="18">18</option>
		<option value="19">19</option>
		<option value="20">20</option>
		<option value="21">21</option>
		<option value="22">22</option>
		<option value="23">23</option>
		<option value="24">24</option>
		<option value="25">25</option>
		<option value="26">26</option>
		<option value="27">27</option>
		<option value="28">28</option>
		<option value="29">29</option>
		<option value="30">30</option>
		<option value="31">31</option>
	</select>

	<label for="fname-date-mm" class="is-hidden">Mois</label>
	<select name="fname-date-mm" id="fname-date-mm">
		<option value="1">Janvier</option>
		<option value="2">Février</option>
		<option value="3">Mars</option>
		<option value="4">Avril</option>
		<option value="5">Mai</option>
		<option value="6">Juin</option>
		<option value="7">Juillet</option>
		<option value="8">Août</option>
		<option value="9">Septembre</option>
		<option value="10">Octobre</option>
		<option value="11">Novembre</option>
		<option value="12">Décembre</option>
	</select>

	<label for="fname-date-yyyy" class="is-hidden">Année</label>
	<select name="fname-date-yyyy" id="fname-date-yyyy">
		<option value="2013">2013</option>
		<option value="2012">2012</option>
		<option value="2011">2011</option>
	</select>

</fieldset>
```

### Checkbox &laquo;&nbsp;CGU&nbsp;&raquo;

```html
<input type="checkbox" value="" name="cb-cgu-1" id="cb-cgu-1" />
<label for="cb-cgu-1" class="label-inline">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam vulputate fringilla orci a tempus. Curabitur tempor ultrices euismod. Sed vel dui dapibus sapien rhoncus elementum sed at elit. Sed venenatis magna quis elit dignissim tempor. Mauris feugiat augue ut mauris consequat</label>
```

### Boutons

```html
<div class="btn-group btn-center">

	<a href="#" class="btn btn-cancel">Bouton lien</a>
	<input type="submit" name="valider" value="Input submit" class="btn" />
	<button type="submit" name="valider" class="btn">Button</button>

</div><!--/btn-group-->
```
