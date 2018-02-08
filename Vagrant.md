## Mise en place

1. Installer [Vagrant](https://www.vagrantup.com/) :warning: 2.0.1 (la version 2.0.2 est buggée) (Au 08/02/2018).

    >  :warning: La virtualisation au niveau du processeur doit être activée dans le BIOS.

    >  :warning: Attention à l'espace disque ! Par défaut, _vagrant_ entrepose ses fichiers dans `.vagrant.d` (dans le repertoire utilisateur), sous windows, faire :
      `setx VAGRANT_HOME = "D:/path/to/vagrant_home"`

    >  :warning: Nécessite powsershell

    > :warning: Nécessite Hyper-V activé - [Installer pour Win7](https://www.microsoft.com/en-us/download/details.aspx?id=7887)
 
1. Gérer les plugins

```bash
vagrant plugin list   # Lister les plugins installés
vagrant plugin update # Mettre à jour

# Installer ces plugins de base :
vagrant plugin install vagrant-hostmanager vagrant-auto_network vagrant-winnfsd vagrant-cachier vagrant-hostsupdater vagrant-vbguest
```

1. Placer le [Vagrant File](https://github.com/cyril-lamotte/frontend/blob/master/config/Vagrantfile) dans le répertoire

    Ou le générer avec `vagrant init BOX_URL`.


## Accès depuis un mobile/tablette

Ajouter cette ligne dans le vagrant file :

```
# Port forwarding for mobile access.
dev.vm.network "forwarded_port", guest: 80, host: 8081
```

> Accéder ensuite à X.X.X.X:8081

## Commandes de base

```bash
vagrant up      # Lancer.
vagrant halt    # Arrêter.
vagrant suspend # Suspendre.
vagrant reload  # Redémarrer.
vagrant ssh     # Se connecter sur la machine.

vagrant global-status # Voir l'état de toutes les box.
vagrant global-status --prune # Nettoyer le dossier global de vagrant.
```

## Éviter le cache de vagrant

```bash
# httpd.conf
EnableSendfile Off
```

## Repackager une box

```
vagrant package --output mynew.box
```