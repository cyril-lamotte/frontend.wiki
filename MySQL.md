## Chemin MySql

> Se placer dans le répertoire de _MySql_ pour l'utiliser (ou avoir `mysql` en variable d'environnement)

```shell
cd D:\wamp\bin\mysql\mysql5.6.17\bin
```


## Intégrer un dump

```shell
mysql.exe -uroot -p [bdd_name] --default-character-set=utf8 < [dump.sql]
```


## Créer une base

```bat
// Log in
mysql -h localhost -u root
```

```mysql
create database IF NOT EXISTS [bdd_name];
```

## Générer un dump

```bat
mysqldump -uroot [bdd_name] > [dump.sql]
```


