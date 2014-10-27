
Ajouter dans `apache/conf/extra/httpd-vhost.conf`

```
# Virtualhost

<VirtualHost *:80>
    DocumentRoot "d:\path\to\website"
    ServerName monaco.local
    ErrorLog "d:\path\to\apache\logs\website.local-error.log"
    CustomLog "d:\path\to\apache\logs\website.local-access.log" common
    DirectoryIndex index.php

    <Directory ""d:\path\to\website">
      Options FollowSymLinks
      AllowOverride All
      Allow from All
    </Directory>

</VirtualHost>
```