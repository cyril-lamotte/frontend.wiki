## HTML

```html
<!-- Favicon -->
<link rel="shortcut icon" type="image/x-icon" href="favicon.ico" />
<link rel="icon" type="image/x-icon" size="16x16 32x32 48x48 64x64" href="favicon.ico" />
```

## favicon.ico

> favicon.ico contient des png de plusieurs formats 16, 32, 48, 64.
> Avec [Imagemagick](http://www.imagemagick.org), on peut générer le fichier ico à partir des fichier png. 

* [Favicon cheat-sheet](https://github.com/audreyr/favicon-cheat-sheet)
* [realfavicongenerator](https://realfavicongenerator.net/)


## Générer un fichier `ico` à partir de `.png` de plusieurs formats

* [imagemagick.org](http://www.imagemagick.org/script/binary-releases.php#windows)
* Utilisation d'imagemagik : https://blog.fynydd.com/create-a-favicon-using-png-images/

ou 

## Procédure

1. Créer d'abord les png aux formats png (format carré), puis générer le favicon
2. Les images doivent être copiées dans le dossier `ImageMagick`
3. Dans une console windows (:warning:  ne fonctionne pas dans `git bash`) :

```bat
D:\ImageMagick-6.8.9-7>convert favicon16.png favicon32.png favicon64.png favicon.ico
```

