Afin de cibler des styles CSS pour Internet Explorer, ne pas créer de feuille de styles spécialisée. Utiliser la syntaxe suivante autour de la balise body pour pouvoir cibler les différentes versions d'IE :

<pre><code>
<!--[if IE 9]><body class="ie ie9"><![endif]-->
<!--[if IE 8]><body class="ie ie8"><![endif]-->
<!--[if IE 7]><body class="ie ie7"><![endif]-->
<!--[if (gt IE 9)|!(IE)]><!--><body><!--<![endif]--></code></pre>

Ainsi, dans le CSS, écrire la ligne “standard”, puis les lignes spécifiques à Internet Explorer.

<pre><code>.test li { padding: 0; background: none; }
.ie7 .test li { overflow: hidden; zoom: 1; }</code></pre>

Limiter le plus possible l’utilisation de ces styles spécifiques. De plus, éviter d’utiliser des hacks CSS (ex : « _margin : » ou « html * » etc.).