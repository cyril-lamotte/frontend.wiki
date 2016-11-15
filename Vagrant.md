## Installation

1. Installer [Vagrant](https://www.vagrantup.com/)
2. [Installer les plugins](http://cops.wiki.jv-its/index.php/Vagrant_plugins) (vagrant-hostmanager & vagrant-auto_network)
3. Placer le [Vagrant File](https://github.com/cyril-lamotte/frontend/blob/master/config/Vagrantfile) dans le répertoire

> La virtualisation au niveau du processeur doit être activée dans le BIOS

## Éviter le cache de vagrant 


```bash
# httpd.conf
EnableSendfile Off
```

## Commandes de base

```bash
vagrant up # Lancer la machine virtuelle.
vagrant halt # Arrêter la machine virtuelle.
vagrant reload # Redémarrer.
vagrant ssh # Se connecter sur la machine.
```

## Repackager une box

```
vagrant package --output mynew.box
```