
## VM

> Le site ne répond pas

Selon les machines, Vagrant n'utilise pas la bonne ip, dans le VagrantFile, changer le `Net/0/V4` en `Net/1/V4`

```
  config.hostmanager.ip_resolver = proc do |vm, resolving_vm|
    if vm.id
      `VBoxManage guestproperty get #{vm.id} "/VirtualBox/GuestInfo/Net/1/V4/IP"`.split()[1]
    end
  end
```

## Erreur sur le dossier `files/`

Probablement à cause du partage windows, changer les droit du dossier en `chmod 775 -R web/sites/default/files`
