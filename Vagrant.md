

1. Installer [Vagrant](https://www.vagrantup.com/)
2. [Installer les plugins](http://cops.wiki.jv-its/index.php/Vagrant_plugins) (vagrant-hostmanager & vagrant-auto_network)
3. Placer le [Vagrant File](https://github.com/cyril-lamotte/frontend/blob/master/config/Vagrantfile) dans le répertoire

> La virtualisation au niveau du processeur doit être activée dans le BIOS

## Lancer la machine virtuelle

```
vagrant up
```

## Arrêter la machine virtuelle

```
vagrant alt
```

## Se connecter sur la machine

```
vagrant ssh
```

## Repackager une box

```
vagrant package --output mynew.box
```