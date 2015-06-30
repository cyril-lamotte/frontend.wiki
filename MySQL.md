## Chemin mysql

> Se placer dans le répertoire de _mysql_ pour l'utiliser

```bat
cd D:\wamp\bin\mysql\mysql5.6.17\bin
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


## Intégrer un dump

```bat
mysql.exe -uroot -p  [bdd_name] --default-character-set=utf8 < [dump.sql]
```

