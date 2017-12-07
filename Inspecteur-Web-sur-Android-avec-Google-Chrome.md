
## Préparer Android (4.0+)

1. Dans l'application `Paramètres`, aller dans `À propos de l’appareil`, puis tapper plusieurs fois sur le Numéro de build/version, un message apparaîtra pour indiqué que le mode développeur est activé.
2. Aller dans le nouveau menu `Options de développement` et cocher `Débogage USB`

## Préparer Chrome (63+)

1. Télécharger et installer le Driver USB sur le site du constructeur de la tablette (liens dans la page http://developer.android.com/tools/extras/oem-usb.html#Win7)
2. Dans devtools, aller dans le menu "..." à coté de la croix de fermeture, puis `More tools > Remote devices`

> Si aucun périphérique n'est détecté, installer le SDK android puis lancer la commande `adb devices` (`adb` se trouve dans Android\android-sdk\platform-tools\)

