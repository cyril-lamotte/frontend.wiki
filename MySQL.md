
## Générer un dump

```bat
mysqldump -uroot [bdd_name] > [dump.sql]
```


## Intégrer un dump

```bat
cd D:\wamp\bin\mysql\mysql5.6.17\bin
mysql.exe -uroot -p [bdd_name] < [dump.sql]
```

