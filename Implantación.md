Configuración de la BD local
----------------------------

```
$ mysql -u root -p < src/sql/create.localdb.sql
```

Crear conexión con la BD
------------------------

Desde la terminal de gvNIX introducimos la orden siguiente:
```
jpa setup --provider HIBERNATE --database MYSQL --databaseName tempojobs --userName tempojobs --password tempojobs --hostName localhost
```
