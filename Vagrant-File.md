
## Accéder au serveur apache depuis un mobile ou via l'ip de l'hôte.

Ajouter cette ligne dans le vagrant file (les ports peuvent être modifiés).

```
config.vm.network "forwarded_port", guest: 8082, host: 8082
```

Le virtualhost apache doit écouter le port "guest".

Ajouter les directives d'écoute de ports (ex: ports.conf /etc/httpd/conf)

```
Listen 80
Listen 8082
Listen 8083
Listen 8084
```

Redémarrer apache, ensuite, accéder à l'url <votre-ip>:8082

