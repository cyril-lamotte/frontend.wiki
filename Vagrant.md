## Mise en place

### Installer [Vagrant](https://www.vagrantup.com/) 2.2.5 (Au 19/09/2019).

>  :warning: La virtualisation au niveau du processeur doit être activée dans le BIOS.

>  :warning: Attention à l'espace disque ! Par défaut, _vagrant_ entrepose ses fichiers dans `.vagrant.d` (dans le repertoire utilisateur), sous windows, faire :
      `setx VAGRANT_HOME = "D:/vagrant_home"`

>  :warning: Nécessite powsershell

### Gérer les plugins

```bash
vagrant plugin list   # Lister les plugins installés
vagrant plugin update # Mettre à jour

# Installer ces plugins de base :
vagrant plugin install vagrant-hostmanager vagrant-auto_network vagrant-winnfsd vagrant-cachier vagrant-hostsupdater 
vagrant-vbguest
```

### Vagrant file

Placer le [Vagrant File](https://github.com/cyril-lamotte/frontend/blob/master/config/Vagrantfile) dans le répertoire
Ou le générer avec `vagrant init BOX_URL`.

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

***
***


## Dossier partagés

```
config.vm.synced_folder "../local", "/remote",
  SharedFoldersEnableSymlinksCreate: true,
  create: true
```

## Bugs rencontrés

- Fichier manquant dans le plugin `vagrant-winnfsd-1.4.0`. FIX: Réinstaller le plugin
- Erreur hostmanager : `No such file or directory - VBoxManage guestproperty get a3e44536-eaeb-4ccf-9c3d-116c1af37182 "/VirtualBox/GuestInfo/Net/1/V4/IP" (Errno::ENOENT)`. FIX : Ajouter le dossier d'installation de VirtualBox dans la variable d'environnement `PATH`.

### Le site ne répond pas

Selon les machines, Vagrant n'utilise pas la bonne ip, dans le VagrantFile, changer le `Net/0/V4` en `Net/1/V4`

```
  config.hostmanager.ip_resolver = proc do |vm, resolving_vm|
    if vm.id
      `VBoxManage guestproperty get #{vm.id} "/VirtualBox/GuestInfo/Net/1/V4/IP"`.split()[1]
    end
  end
```

### Erreur sur le dossier `files/`

Probablement à cause du partage windows, changer les droit du dossier en `chmod 775 -R web/sites/default/files`
