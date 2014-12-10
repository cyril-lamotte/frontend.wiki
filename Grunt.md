## Installation

```coffee
// Mettre à jour Nodejs
npm update -g npm

// Installer grunt
npm install -g grunt-cli

// Installer les plugins (-g : installation globale, --save-dev : Ajouter à package.json )
npm install <plugin-name> --save-dev
```

```npm
// Installer grunt locallement
npm install grunt --save-dev

// Obtenir la version de grunt
grunt -V
```


## Plugins :

PLugins | Description
grunt-html https://github.com/jzaefferer/grunt-html | Détecter les erreurs de code HTML
grunt-contrib-jshint https://github.com/gruntjs/grunt-contrib-jshint | Détecter les erreurs JavaScript
grunt-contrib-watch https://github.com/gruntjs/grunt-contrib-watch | Lancer des taches dès qu'un fichier est modifié / ajouté / supprimé

## Fichiers

Fichiers | Description
package.json | Utilisé par npm pour enegistrer des métadonnées comme les dépendances (Version de grunt / plugins)
Gruntfile.js | Configurer les tâches à lancer

## Sources

* http://gruntjs.com/getting-started