## Gérer les dumps :page_facing_up:

```bash
# Intégrer un dump <
mysql -uroot -p[password] [bdd_name] --default-character-set=utf8 < [dump.sql]

# Générer un dump >
mysqldump -uroot [bdd_name] > [dump.sql]
```

## Exécuter des requêtes

```shell
sudo mysql

# Afficher les bases.
show databases;

# Supprimer une base.
drop database [bdd_name];

# Nouvelle base.
create database IF NOT EXISTS [bdd_name];

# Utiliser une base.
use [bdd_name];

# Afficher les tables
show tables;
```
