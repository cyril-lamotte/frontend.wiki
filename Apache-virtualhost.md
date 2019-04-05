## Restart apache

```bash
sudo httpd -k restart
sudo service httpd restart
sudo systemctl restart httpd
sudo systemctl enable httpd  # Lancer automatiquement apache
```


## Modifier les configurations des `virtualhosts`

```shell
/etc/httpd/conf.d/
ou
apache/conf/extra/httpd-vhost.conf
```

## Virtualhost

```conf
<VirtualHost *:80>
    DocumentRoot "d:\path\to\website"
    ServerName website.local
    ErrorLog "d:\path\to\apache\logs\website.local-error.log"
    CustomLog "d:\path\to\apache\logs\website.local-access.log" common
    DirectoryIndex index.html index.php
    IndexOptions SuppressHTMLPreamble SuppressIcon FoldersFirst IgnoreCase

    <Directory "d:\path\to\website">
      Options Indexes FollowSymLinks MultiViews
      AllowOverride All
      Allow from All
    </Directory>

</VirtualHost>
```

## httpd.conf

```
# Inclure un fichier de configuration
IncludeOptional "/projet/_config/*.conf"
```

## Fichier hosts

```
/etc/hosts
```

## PHP

```
# Obtenir le chemin du fichier de configuration.
php -i | grep php.ini
```