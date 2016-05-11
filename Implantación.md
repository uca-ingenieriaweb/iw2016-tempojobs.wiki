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
entity jpa --class ~.domain.Usuario --testAutomatically
entity jpa --class ~.domain.Empresa --testAutomatically
entity jpa --class ~.domain.Empleado --testAutomatically
entity jpa --class ~.domain.Demandante --testAutomatically
```

A continuación creamos los tipos enumerados:
```
enum type --class ~.reference.ETipo
enum constant --name Empresa
enum constant --name Empleado
enum constant --name Demandante
```

Por último creamos los campos correspondientes a las entidades:
```
field string --fieldName sNombre --sizeMin 3 --sizeMax 32 --class ~.domain.Usuario --comment "Nombre"
field string --fieldName sApellidos --notNull --sizeMin 3 --sizeMax 64 --comment "Apellidos"
field date --fieldName fFechaNac --type java.util.Date --notNull --comment "Fecha de Nacimiento"
field string --fieldName sDireccion --notNull --sizeMin 3 --sizeMax 128 --comment "Dirección"
field string --fieldName sEmail --notNull --sizeMin 6 --sizeMax 128 --comment "Email"
field string --fieldName sTelefono --notNull --sizeMin 9 --sizeMax 16 --comment "Teléfono"
field enum --fieldName eTipo --type ~.reference.ETipo --notNull --comment "Tipo de Usuario"

field string --fieldName sNombre --sizeMin 3 --sizeMax 32 --class ~.domain.Empresa --comment "Nombre"
field string --fieldName sCIF --notNull --sizeMin 9 --sizeMax 16 --comment "CIF"
field string --fieldName sActividadProfesional --notNull --sizeMin 3 --sizeMax 64 --comment "Actividad Profesional"
field number --fieldName iEmpleados --notNull --type java.lang.Integer --comment "Número de Empleados"

field date --fieldName fInicio --type java.util.Date --notNull --class ~.domain.Empleado --comment "Fecha comienzo"
field date --fieldName fFinal --type java.util.Date --notNull --comment "Fecha finalización"
field string --fieldName sPuesto --notNull --sizeMin 3 --sizeMax 32 --comment "Puesto"

field string --fieldName sNombre --sizeMin 3 --sizeMax 32 --class ~.domain.Demandante --comment "Nombre"
field string --fieldName sApellidos --sizeMin 3 --sizeMax 64 --notNull --comment "Apellidos"
field date --fieldName fFechaNac --type java.util.Date --notNull --comment "Fecha de Nacimiento"
field string --fieldName sDireccion --notNull --sizeMin 3 --sizeMax 128 --comment "Dirección"
field string --fieldName sEmail --notNull --sizeMin 6 --sizeMax 128 --comment "Email"
field string --fieldName sTelefono --notNull --sizeMin 9 --sizeMax 16 --comment "Teléfono"

field reference --fieldName UsuarioEmpresa --type ~.domain.Empresa --class ~.domain.Usuario --cardinality ONE_TO_ONE
field reference --fieldName UsuarioEmpleado --type ~.domain.Empleado --cardinality ONE_TO_ONE
field reference --fieldName UsuarioDemandante --type ~.domain.Demandante --cardinality ONE_TO_ONE
field reference --fieldName UsuarioEmpresa --type ~.domain.Empresa --class ~.domain.Empresa --cardinality ONE_TO_ONE
field reference --fieldName UsuarioEmpleado --type ~.domain.Empleado --class ~.domain.Empleado --cardinality ONE_TO_ONE
field reference --fieldName UsuarioDemandante --type ~.domain.Demandante --class ~.domain.Demandante --cardinality ONE_TO_ONE
```

## Generando capa web

```
web mvc setup
web mvc all --package ~.web
```

## Pruebas con Selenium

```
selenium test --controller ~.web.UsuarioController
selenium test --controller ~.web.EmpresaController
selenium test --controller ~.web.EmpleadoController
selenium test --controller ~.web.DemandanteController
```

## Despliegue en Tomcat

Desde el directorio de trabajo del proyecto introducimos:
```
mvn clean compile tomcat7:run
```