### Contenido:
1 [Configuración de la BD local](conf-bd-local)
2 [Crear la conexión con la BD](create-conn-db)

[[Configuración de la BD local|conf-bd-local]]
----------------------------------------------

```
$ mysql -u root -p < src/sql/create.localdb.sql
```

[[Crear conexión con la BD|create-conn-bd]]
-------------------------------------------

Desde la terminal de gvNIX introducimos la orden siguiente:
```
jpa setup --provider HIBERNATE --database MYSQL --databaseName tempojobs --userName tempojobs --password tempojobs --hostName localhost
```

Creando entidades
-----------------

Creamos la entidad Usuario con las siguientes instrucciones:
```
entity jpa --class ~.domain.Usuario
field string --fieldName sNombre --sizeMin 3 --sizeMax 32 --class ~.domain.Usuario
field string --fieldName sApellidos --notNull --sizeMin 3 --sizeMax 64
field date --fieldName fFechaNac --type java.util.Date --notNull
field string --fieldName sDireccion --notNull --sizeMin 3 --sizeMax 128
field string --fieldName sEmail --notNull --sizeMin 6 --sizeMax 128
field string --fieldName sTelefono --notNull --sizeMin 9
field number --fieldName iTipo --notNull --type java.lang.Integer
```