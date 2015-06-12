> Source : http://gruntjs.com/getting-started

## Installation

```node
// Mettre à jour Nodejs
npm update -g npm

// Installer grunt
npm install -g grunt-cli

// Installer les plugins (-g : installation globale, --save-dev : Ajouter à package.json )
npm install <plugin-name> --save-dev
```

```node
// Installer les plugins
npm install

// Installer grunt localement
npm install grunt --save-dev

// Obtenir la version de grunt
grunt -V
```

## Fichiers

Fichiers     | Description
-------------|-------------
[package.json](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/package.json) | Utilisé par npm pour enegistrer des métadonnées comme les dépendances (Version de grunt / plugins)
[Gruntfile.js](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/Gruntfile.js) | Configurer les tâches à lancer


## Plugins

Plugins              | Description
---------------------|----------------------------------
grunt-html           | Détecter les erreurs de code HTML
grunt-contrib-jshint | Détecter les erreurs JavaScript
grunt-contrib-watch  | Lancer des taches dès qu'un fichier est modifié / ajouté / supprimé


## Lancer une tache

```node
grunt <tache>
```