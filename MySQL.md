## Chemin MySql

> Se placer dans le répertoire de _MySql_ pour l'utiliser (ou avoir `mysql` en variable d'environnement)

```bash
cd D:\wamp\bin\mysql\mysql5.6.17\bin
cd D:\wamp64\bin\mysql\mysql5.7.11\bin
```


## Intégrer un dump

```bash
mysql.exe -uroot -p [bdd_name] --default-character-set=utf8 < [dump.sql]
```

## Générer un dump

```bat
mysqldump -uroot [bdd_name] > [dump.sql]
```

## Utiliser une base et lister les bases / tables

```
show databases;
use x;
show tables;
```

## Créer une base

```shell
sudo mysql
```

```shell
// Log in
mysql -h localhost -u root
```

```mysql
create database IF NOT EXISTS [bdd_name];
DROP DATABASE bdd_name;
```



