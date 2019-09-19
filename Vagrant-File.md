
## Accès depuis un mobile/tablette

Ajouter cette ligne dans le `VagrantFile` :

```
# Port forwarding for mobile access.
dev.vm.network "forwarded_port", guest: 8082, host: 8082
```

> Accéder ensuite à votre ip + le port, exemple X.X.X.X:8082


## Le virtualhost apache doit écouter le port "guest".

Ajouter les directives d'écoute de ports (ex: ports.conf /etc/httpd/conf)

`sudo vim /etc/httpd/conf/ports.conf`

```
Listen 80
Listen 8080
Listen 8081
Listen 8082
Listen 8083
Listen 8084
```

Et ajouter le port dans la déclaration du virtualhost (`/etc/httpd/conf.d`) :

`cd /etc/httpd/conf.d/`

`sudo vim your-config-file.conf`

```
<VirtualHost *:80 *:8082>
```


Redémarrer apache avec `sudo systemctl restart httpd`, puis accéder à l'url <votre-ip>:8082

