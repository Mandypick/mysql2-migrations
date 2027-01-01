# Mysql2 Migraciones en CLI y por lotes :: Proyectos tipo módulo :: v4.1.0
- Crea y administra migraciones mediante CLI y por lotes con mysql2 en repositorios tipo módulo.

# ⚠️ Advertencia
- Este paquete se debe usar con la sintaxis ESM ("import"/"export"), no CommonJS ("require")
- Cambia la configuración en package.json a "type":"module"

# ✨ Funcionamiento básico
- Con esta librería, usando entradas (CLI) o parámetros (functions), puedes crear y ejecutar archivos de migración (.js) tipo módulo que contienen las propiedades "up", "down" y "description".
El nombre de cada archivo de migración comienza con una marca de tiempo, que se usa para registrarlo en la tabla de control de migraciones de la base de datos del proyecto.
Si el evento "up" o "down" está vacío, la marca de tiempo se registra en la tabla y la salida o respuesta indica una migración exitosa con advertencias.
Si mysql2 falla al ejecutar la consulta, se retorna el mensaje de error.

# ⚙️ Configuración

#### 📌 Paso 1

- Instalar dependencias
- Primero deberías instalar la dependencia "mysql2" en tu proyecto

```console
npm i mysql2
npm i mysql2-migrations
```

#### 📌 Paso 2
- Ejecuta el script para añadir los archivos de configuración en el ambiente (recuerda: al terminar, añade las credenciales en la instancia de la clase de migración)
    
```console
npx mysql2-migrations init
```
- Salida de ejemplo
```text
 ⚡️init mysql2-migrations

 Creating config directory..
 ⚡️Created config directory! OK

 Creating migrations directory..
 ⚡️Created migrations directory! OK

 Add scripts commands to package..
 ⚡️Scripts commands added to package.json! OK

 Creating file config..
 ⚡️Config file created! OK, path: C:\Users\user\source\repos\test\mysql2-migrations\migrations_config.js

 Creating file(batch) config..
 ⚡️Config file batch created! OK, path: C:\Users\user\source\repos\test\mysql2-migrations\migrations_config_batch.js
```

### 📌 Paso 3 (Opcional: Configura el ambiente por ti mismo)
    
#### 1. Crea una carpeta en la raíz del ambiente con el nombre "mysql2-migrations"
#### 2. Crea un archivo "migrations_config.js" en la carpeta "mysql2-migrations" con la siguiente configuración (añade tus credenciales aquí)
- Usa la clase "MigrationCLI" como única instancia para CLI (operación desde la consola)
    
```javascript
import { MigrationCLI } from 'mysql2-migrations'

// Use esta instancia para ejecutar migraciones desde consola solamente
const db_query = new MigrationCLI({
    "host": "127.0.0.1",     // dirección del host de MySQL
    "port": 3306,            // puerto del servidor MySQL
    "user": "root",          // usuario de MySQL con permisos para crear/alterar/eliminar tablas
    "password": "password",  // contraseña de MySQL
    "database": "test_db",   // nombre de la base de datos objetivo
    "table_migrations_name": "table_migrations_app",  // tabla a usar para registrar migraciones ejecutadas (mínimo 2, máximo 60 caracteres; solo letras, números y guion bajo)
    "show_query": false,     // imprime la sentencia SQL ejecutada por cada migración (herramienta de depuración)
    "skip_migration_error": false, // continúa ejecutando el resto de las migraciones cuando una consulta falla; esto puede ocultar errores reales, por ejemplo: archivos de migración con consultas vacías en "down" o "up", errores de sintaxis en una consulta SQL específica
    "show_depuration": true  // registro del objeto final retornado por el comando CLI (recomendado)
})

db_query.start()
```

#### 3. Crea el archivo "migrations_config_batch.js" en la carpeta "mysql2-migrations" con la siguiente configuración (añade tus credenciales aquí)
- Usa la clase "MigrationBatch" como instancia reutilizable para Node (operación desde un archivo común js)
    
```javascript
import { MigrationBatch } from 'mysql2-migrations'
// Use esta instancia para ejecutar migraciones secuenciales
// Los parámetros recibidos son los mismos descritos antes en "MigrationCLI"
const db_query = new MigrationBatch({
    host : "127.0.0.1",
    port : 3306,
    user : "root",
    password : "password",
    database : "test_db",
    table_migrations_name : "table_migrations_app",
    show_query : false,
    skip_migration_error : false,
    show_depuration : true
})

// exporta la instancia para usarla desde otra librería común o secuencia
export default db_query
```

#### 4. Crea una subcarpeta "migrations" dentro de la carpeta "mysql2-migrations":

- root_app/
    - mysql2-migrations/
        - migrations_config.js
        - migrations_config_batch.js
        - migrations/

#### 5. Añade los comandos en la propiedad "scripts" del package.json (Opcional):
- Los comandos(scripts en package.json) son solo atajos; si quiere priorizar la seguridad de la aplicación, puede ingresar la instrucción completa en la consola.
```console
node mysql2-migrations/migrations_config.js create <name>
node mysql2-migrations/migrations_config.js refresh
node mysql2-migrations/migrations_config.js up 
node mysql2-migrations/migrations_config.js up <index>
node mysql2-migrations/migrations_config.js migrate
node mysql2-migrations/migrations_config.js down
node mysql2-migrations/migrations_config.js down <index>
node mysql2-migrations/migrations_config.js rollback
node mysql2-migrations/migrations_config.js status
```
- Estos comandos se añaden automáticamente en el paso 2.
```javascript
"scripts": {
    "db_create": "node mysql2-migrations/migrations_config.js create",
    "db_refresh": "node mysql2-migrations/migrations_config.js refresh",
    "db_migrate": "node mysql2-migrations/migrations_config.js up",          
    "db_migrate_all": "node mysql2-migrations/migrations_config.js migrate",
    "db_rollback": "node mysql2-migrations/migrations_config.js down",
    "db_rollback_all": "node mysql2-migrations/migrations_config.js rollback",
    "db_status": "node mysql2-migrations/migrations_config.js status"
}
```

# 📦 Descripción de comandos para la instancia por consola CLI (MigrationCLI)
    
## 🛠️ **db_create**       
#### Crear archivo para migración:
```console
npm run db_create create_users_table
```
- Salida de ejemplo
```text
 >> File Migration: 1798739407667_create_users_table.js Path: C:\Users\user\source\repos\test\mysql2-migrations\migrations <<
HOSTNAME Command  >> CREATE <<  Finished!
mysql2-migrations log:  { status: true, file_name: '1798739407667_create_users_table.js' }
```
- Salida con error escribiendo un nombre de archivo con un carácter no permitido
```text
HOSTNAME Migration file name can contain alphabets, numbers, hyphen or underscore and max 200 characters!
HOSTNAME Command  >> CREATE <<  Finished!
mysql2-migrations log:  {
  status: false,
  error: ' Migration file name can contain alphabets, numbers, hyphen or underscore and max 200 characters!'
}
```

### Edite el archivo de migración generado y añada las sentencias para el evento "up" y "down" según sea necesario; también puede añadir una descripción
```text
export default {
    "description": "Description of migration: 1798739407667",
    "up":
    `
	CREATE TABLE users (
		user_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
		name VARCHAR(100) NOT NULL,
		surname VARCHAR(100) NOT NULL,
		created_at DATETIME(6) NOT NULL,
		updated_at DATETIME(6) NOT NULL,
		PRIMARY KEY (user_id)
	)
    `,
    "down": "DROP TABLE users"
}
```

## 🛠️ **db_migrate**
#### Migrar el último archivo pendiente: 
```console
npm run db_migrate
```
- Salida de ejemplo
```text
{
  status: true,
  type: 'up',
  error: 'No new migrations pending! ',
  action: "Executig 'npm run db_migrate_all' once command.."
}
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```

#### Migrar un archivo por índice:
```console
npm run db_migrate <index>
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE TO INDEX <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```

## 🛠️ **db_migrate_all**  
#### Migrar todos los archivos pendientes:
```console
npm run db_migrate_all
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```
#### Si ya existe:
- Salida de ejemplo
```text
Warning Already exist migration for index: 0 1798739407667_create_users_table.js
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```

## 🛠️ **db_rollback**
#### Revertir la última migración: 
```javascript
npm run db_rollback
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

#### Revertir la última migración por índice:
```javascript
npm run db_rollback <index>
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK TO INDEX <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

## 🛠️ **db_rollback_all**
#### Revertir todas las migraciones: 
```javascript
npm run db_rollback_all
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

## 🛠️ **db_status**
#### Verifica la integridad de las migraciones y los índices de las migraciones ejecutadas y pendientes:
- El `index` mostrado aquí es exactamente el argumento `<index>` usado por `db_migrate <index>` y `db_rollback <index>` (no se aplica desplazamiento)
- Los estados pueden ser: "MIGRATED", "PENDING", "UNDEFINED"
- Las advertencias pueden ser: "FILE-NO-FOUND","EVENT-UP-EMPTY","EVENT-DOWN-EMPTY"
```javascript
npm run db_status
```
- Salida de ejemplo, en este caso se muestra la salida con errores provocados: un registro de migración sin archivo y dos migraciones con igual marca de tiempo
```text
⚡️ Start - Read Status Files
Status: PENDING
{
  index: 0,
  file: '1798739407667_create_users_table copy.js',
  status: 'PENDING',
  warnings:  [ 'EVENT-UP-EMPTY', 'EVENT-DOWN-EMPTY' ],
  description: 'Description of migration: 1798739407667'
}


Status: PENDING
{
  index: 1,
  file: '1798739407667_create_users_table.js',
  status: 'PENDING',
  warnings: [],
  description: 'Description of migration: 1798739407667'
}


👍 End - Read Status Files

⚡️ Start - Read Warnings Registered
Status: UNDEFINED Warning:  Migration file 1798739407669 no found!, remove the timestamp from the table_migrations_app table or recover the file in the migrations folder!
{
  register: 1798739407669,
  status: 'UNDEFINED',
  warning: 'FILE-NO-FOUND'
}


👍 End - Read Warnings Registered

⚡️ Start - Read Warnings Repeated
File repeated: 1798739407667 Warning:  Migration file 1798739407667 is repeated!, you should remove the most recent file and redo(npm run db_create name_file_example) the migration file to prevent unexpected errors!
👍 End - Read Warnings Repeated

HOSTNAME Command  >> STATUS <<  Finished!
mysql2-migrations log:  { status: true, migrated: 1, files: 2, repeated: 1 }
```

## 🛠️ **db_refresh**
#### Revertir y rehacer todas las migraciones (PRECAUCIÓN: PÉRDIDA DE DATOS, no es recomendable): 
```javascript
npm run db_refresh
```
- Salida de ejemplo
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```
- Salida de ejemplo con error donde no existe el archivo de migración pero sí el registro
```text
mysql2-migrations log:  {
  status: false,
  type: 'down',
  warning: 'Event type down is empty?',
  error: 'Migration file or event type in 1798739407668 no found!, remove the timestamp from the table_migrations_app table or recover the file in the migrations folder or verify the property down in the migration file!'
}
```
- Salida de ejemplo con error donde hay una consulta duplicada en dos archivos con igual marca de tiempo
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 1 Description: Description of migration: 1798739407667
HOSTNAME Failed Query! UP, message: Table 'users' already exists
mysql2-migrations log:  { status: false, error: "Table 'users' already exists" }
```

## ℹ️ **También puede ejecutar migraciones "up" y "down" directamente**
#### LAS MIGRACIONES DIRECTAS NO SE GUARDARÁN EN LA TABLA DE REGISTRO "table_migrations_app" (en esta tabla se almacenan las marcas de tiempo en orden de cada archivo de migración)
#### Se recomienda no mezclar migraciones directas con las registradas en la base de datos
#### Use esta función solamente para ejecutar migraciones (consultas) que no serán registradas en la base de datos y que esté seguro de que no causarán problemas en el futuro.
#### Por favor no use marcas de tiempo en los nombres de archivos, puede usar nombres con este formato, ejemplo: "direct_create_users_table.js"
    
### ✅ Ejemplo tipo "up":
```console
node mysql2-migrations/migrations_config.js run direct_create_users_table.js up
```
- Salida de ejemplo para una consulta directa "up" exitosa
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: true, message: 'Direct query executed successfully!' }
```

- Salida de ejemplo para una consulta directa "up" no exitosa (este mensaje varía según el error)
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Failed Query! UP, message: Table 'users' already exists
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: false, error: "Table 'users' already exists" }
```

### ✅ Ejemplo tipo "down":
```console
node mysql2-migrations/migrations_config.js run direct_create_users_table.js down
```
- Salida de ejemplo para una consulta directa "down" exitosa
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: true, message: 'Direct query executed successfully!' }
```
- Salida de ejemplo para una consulta directa "down" no exitosa (este mensaje varía según el error)
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: -1 Description: Description of migration: 1798739407667
HOSTNAME Failed Query! DOWN, message: Unknown table 'test_db.users'
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: false, error: "Unknown table 'test_db.users'" }
```

# 🧩 Descripción de comandos para la instancia por lotes (MigrationBatch) 
### Las migraciones por lotes soportan los comandos (parámetros) esenciales de la instancia CLI.

#### Puede usar la instancia por lotes para ejecutar migraciones mediante una solicitud HTTPS o ejecución secuencial desde otra función
#### Los parámetros que recibe son: {"command":"db_migrate","indexMigration":0,"nameFileMigration":"example_migration_file.js"} combinados según se necesite
- En una solicitud
```javascript
const params1 = {"command":"db_migrate_all"}
await db_query.start(params1).then((result)=>{
    // hacer algo con el resultado
    return res.status(200).json(result)
}).catch((e)=>{ 
    // hacer algo con el error
    res.status(500).json({"message":"Error al ejecutar una migración con mysql2-migrations"})
})

// No cierre el pool de conexiones si necesita reusarlo continuamente; para reabrirlo necesita otra instancia o reiniciar el ambiente.
db_query.closePool(); // Cierre el pool de conexiones de mysql2 después de ejecutar las migraciones secuencialmente.
```
- En otras funciones
```javascript
// ejemplo de una migración directa
const params1 = {"command":"db_migrate","nameFileMigration":"example_migration_file.js"}
const result1 = await db_query.start(params1)
console.log("resultado 1 de migración por lote:", result1)
    
// ejemplo de una reversión por índice
const params2 = {"command":"db_rollback","indexMigration":2}
const result2 = await db_query.start(params2)
console.log("resultado 2 de migración por lote:", result2)

// No cierre el pool de conexiones si necesita reusarlo continuamente; para reabrirlo necesita otra instancia o reiniciar el ambiente.
db_query.closePool(); // Cierre el pool de conexiones de mysql2 después de ejecutar las migraciones secuencialmente para liberar recursos.
```

## 🛠️ **db_migrate**  
#### Migrar el último archivo pendiente: 
```javascript
const params = {"command":"db_migrate"}
const result= await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta en una consulta exitosa
```text
{
    "status": true,
    "message": "No more querys UP to running!",
    "events": [
	    {
		    "file": "1798739407667_create_users_table.js",
		    "status": true,
		    "message": "Query type UP executed successfully!",
		    "migration": {
			    "description": "Description of migration: 1798739407667",
			    "query": " no show ",
			    "index": 0
		    }
	    }
    ],
    "warnings_events": [
	    {
		    "status": true,
		    "type": "up",
		    "error": "No new migrations pending! ",
		    "action": "Executig 'db_migrate_all' once function.."
	    }
    ],
    "command": ">> MIGRATE - BATCH <<"
}
```
#### Migrar un archivo por índice: 
```javascript
const params = {"command":"db_migrate","indexMigration":0}
const result= await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
    "status": true,
    "message": "No more querys DOWN to running!",
    "events": [
	    {
		    "file": "1798739407667_create_users_table.js",
		    "status": true,
		    "message": "Query type DOWN executed successfully!",
		    "migration": {
			    "description": "Description of migration: 1798739407667",
			    "query": " no show ",
			    "index": 0
		    }
	    }
    ],
    "warnings_events": [],
    "command": ">> ROLLBACK TO INDEX - BATCH <<"
}
```

## 🛠️ **db_migrate_all**  
#### Migrar todos los archivos pendientes:
```javascript
const params = {"command":"db_migrate_all"}
const result= await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
	"status": true,
	"message": "No more querys UP to running!",
	"events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": true,
			"message": "Query type UP executed successfully!",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		}
	],
	"warnings_events": [],
	"command": ">> MIGRATE ALL - BATCH <<"
}
```

- Respuesta de una migración no exitosa, en este caso ya realizada
```text
{
	"status": true,
	"message": "No more querys UP to running!",
	"events": [],
	"warnings_events": [
		{
			"status": false,
			"type": "up",
			"error": "Already exist migration for 1798739407667_create_users_table.js",
			"index": 0,
			"action": "Skipping..."
		}
	],
	"command": ">> MIGRATE ALL - BATCH <<"
}
```
- Respuesta de una migración exitosa con advertencias
```text
{
	"status": true,
	"message": "No more querys UP to running!",
	"events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": true,
			"message": "Query type UP executed successfully!",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		},
		{
			"file": "1798739407668_create_sales_table.js",
			"status": true,
			"warning": "Query type UP is empty!",
			"migration": {
				"description": "Description of migration: 1798739407668",
				"query": " no show ",
				"index": 1
			}
		}
	],
	"warnings_events": [],
	"command": ">> MIGRATE ALL - BATCH <<"
}
```
## 🛠️ **db_rollback**
#### Revertir la última migración:
```javascript
const params = {"command":"db_rollback"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
	"status": true,
	"message": "No more querys DOWN to running!",
	"events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": true,
			"message": "Query type DOWN executed successfully!",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		}
	],
	"warnings_events": [],
	"command": ">> ROLLBACK - BATCH <<"
}
```
- Respuesta de una migración no exitosa, en este caso no hay migraciones registradas aún, la respuesta varía según el caso
```text
{
	"status": false,
	"type": "down",
	"message": "No migrations registered!",
	"command": ">> ROLLBACK - BATCH <<"
}
```

#### Revertir una migración por índice:
```javascript
const params = {"command":"db_rollback","indexMigration":0}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa, la respuesta varía según el caso
```text
{
	"status": true,
	"message": "No more querys DOWN to running!",
	"events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": true,
			"message": "Query type DOWN executed successfully!",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		}
	],
	"warnings_events": [],
	"command": ">> ROLLBACK TO INDEX - BATCH <<"
}
```
- Respuesta de una migración no exitosa, la respuesta varía según el caso
```text
{
	"status": false,
	"events": [],
	"warnings_events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": false,
			"warning": "Failed Query! DOWN, message: Unknown table 'test_db.users'",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		}
	],
	"command": ">> ROLLBACK TO INDEX - BATCH <<"
}
```

## 🛠️ **db_rollback_all**
#### Revertir todas las migraciones:
```javascript
const params = {"command":"db_rollback_all"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
	"status": true,
	"message": "No more querys DOWN to running!",
	"events": [
		{
			"file": "1798739407667_create_users_table.js",
			"status": true,
			"message": "Query type DOWN executed successfully!",
			"migration": {
				"description": "Description of migration: 1798739407667",
				"query": " no show ",
				"index": 0
			}
		}
	],
	"warnings_events": [],
	"command": ">> ROLLBACK ALL - BATCH <<"
}
```

## 🛠️ **db_status**
#### Compara los archivos con los registros y verifica las propiedades "up" y "down", el estado de migración y los índices:
- El `index` mostrado aquí es exactamente el parámetro usado en "indexMigration" (no se aplica desplazamiento)
- Los estados pueden ser: "MIGRATED", "PENDING", "UNDEFINED"
- Las advertencias pueden ser: "FILE-NO-FOUND","EVENT-UP-EMPTY","EVENT-DOWN-EMPTY"
```javascript
const params = {"command":"db_status"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una solicitud exitosa con archivos en conflicto, errores u observaciones
```text
{
	"status": true,
	"migrated": 1,
	"files": 2,
	"repeated": 1,
	"events": {
		"warnings_events": [
			{
				"index": 0,
				"file": "1798739407667_create_users_table copy.js",
				"status": "PENDING",
				"warnings": [
					"EVENT-UP-EMPTY",
					"EVENT-DOWN-EMPTY"
				],
				"description": "Description of migration: 1798739407667"
			},
			{
				"index": 1,
				"file": "1798739407667_create_users_table.js",
				"status": "PENDING",
				"warnings": [],
				"description": "Description of migration: 1798739407667"
			}
		],
		"warnings_registered": [
			{
				"register": 1798739407699,
				"status": "UNDEFINED",
				"warning": "FILE-NO-FOUND"
			}
		],
		"warnings_repeated": [
			{
				"file": "1798739407667",
				"warning": "Migration file 1798739407667 is repeated!"
			}
		]
	},
	"command": ">> STATUS - BATCH <<"
}
```

## 🛠️ **db_refresh**
#### Revertir y rehacer todas las migraciones (PRECAUCIÓN: PÉRDIDA DE DATOS, no es recomendable):
```javascript
const params = {"command":"db_refresh"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una solicitud exitosa con advertencias
```text
{
	"status": true,
	"down": {
		"status": true,
		"message": "No more querys DOWN to running!",
		"events": [
			{
				"file": "1798739407668_create_sales_table.js",
				"status": true,
				"warning": "Query type DOWN is empty!",
				"migration": {
					"description": "Description of migration: 1798739407668",
					"query": " no show ",
					"index": 1
				}
			},
			{
				"file": "1798739407667_create_users_table.js",
				"status": true,
				"message": "Query type DOWN executed successfully!",
				"migration": {
					"description": "Description of migration: 1798739407667",
					"query": " no show ",
					"index": 0
				}
			}
		],
		"warnings_events": []
	},
	"up": {
		"status": true,
		"message": "No more querys UP to running!",
		"events": [
			{
				"file": "1798739407667_create_users_table.js",
				"status": true,
				"message": "Query type UP executed successfully!",
				"migration": {
					"description": "Description of migration: 1798739407667",
					"query": " no show ",
					"index": 0
				}
			},
			{
				"file": "1798739407668_create_sales_table.js",
				"status": true,
				"warning": "Query type UP is empty!",
				"migration": {
					"description": "Description of migration: 1798739407668",
					"query": " no show ",
					"index": 1
				}
			}
		],
		"warnings_events": []
	},
	"command": ">> REFRESH - BATCH <<"
}
```

## ℹ️ **También puede ejecutar migraciones "up" y "down" directamente**
#### LAS MIGRACIONES DIRECTAS NO SE GUARDARÁN EN LA TABLA DE REGISTRO "table_migrations_app" (en esta tabla se almacenan las marcas de tiempo en orden de cada archivo de migración)
#### Se recomienda no mezclar migraciones directas con las registradas en la base de datos
#### Use esta función solamente para ejecutar migraciones (consultas) que no serán registradas en la base de datos y que esté seguro de que no causarán problemas en el futuro.
#### Por favor no use marcas de tiempo en los nombres de archivos, puede usar nombres con este formato, ejemplo: "directo_crear_tabla_usuarios.js"
    
### ✅ Ejemplo tipo "up":

```javascript
const params = {"command":"db_migrate","nameFileMigration":"directo_crear_tabla_usuarios.js"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
	"status": true,
	"message": "Direct query executed successfully!",
	"event": {
		"description": "Migración directa para crear usuarios",
		"query": " no show ",
		"index": -1
	},
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

- Respuesta de una migración no exitosa, la respuesta varía según el caso
```text
{
	"status": false,
	"error": "Table 'users' already exists",
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

### ✅ Ejemplo tipo "down":
```javascript    
const params = {"command":"db_rollback","nameFileMigration":"directo_crear_tabla_usuarios.js"}
const result = await db_query.start(params)
console.log("resultado de migración por lote:", result)
```
- Respuesta de una migración exitosa
```text
{
	"status": true,
	"message": "Direct query executed successfully!",
	"event": {
		"description": "Migración directa para crear usuarios",
		"query": " no show ",
		"index": -1
	},
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

- Respuesta de una migración no exitosa, la respuesta varía según el caso
```text
{
	"status": false,
	"error": "Unknown table 'test_db.users'",
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

# 🔥 Ayuda

#### Para obtener una lista rápida de comandos escribe en la consola: 
```console
npx mysql2-migrations help
```
```text
cli commands (only for MigrationCLI instance)
┌─────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────┐
│ (index)                     │ Values                                                                                   │
├─────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────┤
│ npx mysql2-migrations init  │ 'Create files and initialize configuration environment(overwrite current configuration)' │
│ npx mysql2-migrations help  │ 'Show descriptions commands - help'                                                      │
│ npm run db_create <name>    │ 'Create file to migrate, use: npm run db_create create_example_table'                    │
│ npm run db_refresh          │ 'Undo and redo all migrations (CAUTION DATA LOSS)'                                       │
│ npm run db_migrate          │ 'Migrate last files pending'                                                             │
│ npm run db_migrate <index>  │ 'Migrate file with index, use: npm run db_migrate 0 (index starts from 0)'               │
│ npm run db_migrate_all      │ 'Migrate all files pending'                                                              │
│ npm run db_rollback         │ 'Undo latest migration'                                                                  │
│ npm run db_rollback <index> │ 'Undo migration with index, use: npm run db_rollback 0 (index starts from 0)'            │
│ npm run db_rollback_all     │ 'Undo all migrations'                                                                    │
│ npm run db_status           │ 'Check migrations integrity, check indexes of pending and executed migrations'           │
└─────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────┘
batch commands (only for MigrationBatch instance), please see documentation for usage
┌─────────────────┬────────────────────────────────────────────────────────────────────────────────────┐
│ (index)         │ Values                                                                             │
├─────────────────┼────────────────────────────────────────────────────────────────────────────────────┤
│ db_refresh      │ 'Refresh all migrations (CAUTION DATA LOSS)'                                       │
│ db_migrate_all  │ 'Migrate all migrations pending'                                                   │
│ db_migrate      │ 'Execute last migration pending, up migration with index or direct migration file' │
│ db_rollback     │ 'Undo latest migration, down migration with index or direct migration file'        │
│ db_rollback_all │ 'Undo all migrations'                                                              │
│ db_status       │ 'Status of migrations integrity, check indexes of pending and executed migrations' │
└─────────────────┴────────────────────────────────────────────────────────────────────────────────────┘
Commands don't works!, reminder attach commands npm(only) in scripts property package.json file (run 'npx mysql2-migrations init')
DB Credentials must be set in MigrationCLI() and MigrationBatch() instances (see migrations_config.js and migrations_config_batch.js)
visit: https://www.npmjs.com/package/mysql2-migrations
```

## 💡 Recomendaciones de uso
- No suba credenciales al repositorio: léalas desde variables de entorno (`process.env`) en `migrations_config.js` y `migrations_config_batch.js`.
- No publique credenciales reales en el repositorio. Los valores `root`, `password` y `test_db` de esta guía son ilustrativos.
- Manténga los nombres de archivos generados con su marca de tiempo. No reutilice una misma marca de tiempo para dos migraciones.
- Haga un respaldo de la base de datos antes de usar `db_rollback_all` o `db_refresh`.
- Evita `db_refresh` y las operaciones `down` en entornos con datos importantes sin una copia de seguridad verificada.
- Mantenga `skip_migration_error` en `false`, sobre todo en producción.
- En la respuesta por lotes no revise solo `status`: revise también `warnings_events` y cada elemento de `events`.
- En un servidor, no llame a `closePool()` dentro de cada solicitud; hágalo al apagar la aplicación o al finalizar la ejecución de todas la migraciones necesarias.
- Si expone las migraciones mediante HTTPS, proteja la ruta con autenticación y autorización, y no reciba `command` ni `nameFileMigration` directamente del cliente.
- Ejecuta `npm run db_status` antes de aplicar cambios y revisa los estados `MIGRATED`, `PENDING` y `UNDEFINED`, así como las advertencias.
- `closePool()` libera el grupo de conexiones; no lo llame mientras necesite reutilizar la misma instancia.
- Los resultados de ejemplo son orientativos; comprueba `status`, `events` y `warnings_events` en lugar de depender del texto literal de los mensajes.

## 🎯 Gracias por usar esta librería
