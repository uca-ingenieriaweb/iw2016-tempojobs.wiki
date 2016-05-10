### Contenido:
1. [Configuración de la BD local](#configuración-de-la-bd-local)
2. [Crear la conexión con la BD](#crear-conexión-con-la-bd)
3. [Creando entidades](#creando-entidades)
4. [Generando capa web](#generando-capa-web)
5. [Pruebas con Selenium](#pruebas-con-selenium)
6. [Despliegue en Tomcat](#despliegue-en-tomcat)


## Configuración de la BD local

```
$ mysql -u root -p < src/sql/create.localdb.sql
```

## Crear conexión con la BD

Desde la terminal de gvNIX introducimos la orden siguiente:
```
jpa setup --provider HIBERNATE --database MYSQL --databaseName tempojobs --userName tempojobs --password tempojobs --hostName localhost
```

## Creando entidades

Creamos la entidad Usuario y las entidades relacionadas 1 a 1 con Usuario, que son Empresa, Empleado y Demandante, con las siguientes instrucciones:
```
entity jpa --class ~.domain.Usuario
entity jpa --class ~.domain.Empresa
entity jpa --class ~.domain.Empleado
entity jpa --class ~.domain.Demandante
field string --fieldName sNombre --sizeMin 3 --sizeMax 32 --class ~.domain.Usuario
field string --fieldName sApellidos --notNull --sizeMin 3 --sizeMax 64
field date --fieldName fFechaNac --type java.util.Date --notNull
field string --fieldName sDireccion --notNull --sizeMin 3 --sizeMax 128
field string --fieldName sEmail --notNull --sizeMin 6 --sizeMax 128
field string --fieldName sTelefono --notNull --sizeMin 9
field number --fieldName iTipo --notNull --type java.lang.Integer
field string --fieldName sNombre --sizeMin 3 --sizemax 32 --class ~.domain.Empresa
```

## Generando capa web

```
web mvc setup
web mvc all --package ~.web
```

## Pruebas con Selenium

```
selenium test --controller ~.web.UsuarioController
```

## Despliegue en Tomcat

Desde el directorio de trabajo del proyecto introducimos:
```
mvn clean compile tomcat7:run
```