## Gérer les dumps

```bash
# Intégrer un dump <
mysql -uroot -p [bdd_name] --default-character-set=utf8 < [dump.sql]

# Générer un dump >
mysqldump -uroot [bdd_name] > [dump.sql]
```

## Exécuter des requêtes

```shell
sudo mysql
```

## Gérer les bases de données

```mysql
show databases;
drop database [bdd_name];
create database IF NOT EXISTS [bdd_name];
```

```
use [bdd_name];
show tables;
```




