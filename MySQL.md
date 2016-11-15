## Intégrer un dump

```bash
mysql -uroot -p [bdd_name] --default-character-set=utf8 < [dump.sql]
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



