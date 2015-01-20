## HTML

```html
<!-- Favicon -->
<link rel="shortcut icon" type="image/x-icon" href="favicon.ico" />
<link rel="icon" type="image/x-icon" size="16x16 32x32 48x48 64x64" href="favicon.ico" />
```

## favicon.ico

favicon.ico contient des png de plusieurs formats 16, 32, 48, 64.
Avec [Imagemagick](http://www.imagemagick.org), on peut générer le fichier ico à partir des fichier png. 

* [imagemagick.org](http://www.imagemagick.org/script/binary-releases.php#windows)
* Utilisation d'imagemagik : https://blog.fynydd.com/create-a-favicon-using-png-images/
* [Favicon cheat-sheet](https://github.com/audreyr/favicon-cheat-sheet)

```bat
D:\ImageMagick-6.8.9-7>convert favicon16.png favicon32.png favicon64.png favicon
.ico
```