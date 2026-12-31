#  Mysql2 Migraciones en CLI y Lote :: Proyectos tipo modulo
- Crar y administrar migraciones mediante CLI y por lotes con mysql2 en repositorios tipo modulo.

# 📫 Advertencia
- Este paquete se debe usar con la sintaxis ESM ("import"/"export"), no CommonJS ("require")
- Cambia la configuración en package.json a "type":"module"

# 🧠 Configuración

- Paso 1

    - Instalar dependencias
    - Primero deberias instalar la dependencia "mysql2" en tu proyecto

    ```javascript
    npm i mysql2
    npm i mysql2-migrations
    ```

- Paso 2
    - Ejecuta el script para añadir los archivos de configuración en el ambiente (Recuerda: Añade las credenciales en la instancia de la clase migración al terminar)
    
    ```javascript
    npx mysql2-migrations init
    ```
    <img width="982" height="288" alt="npx init" src="https://github.com/user-attachments/assets/c75e6312-ba06-4a2e-9111-6754fa458c09" />

- Paso 3 (Opcional: Configura el ambiente por ti mismo)
    
    - 1. Crea una carpeta en al raiz del ambiente con el nombre "mysql2-migrations"
    - 2. Crea un archivo "migrations_config.js" en la carpeta "mysql2-migrations" con la siguiente configuración (añade tus credenciales aquí)
    - Usa la clase "MigrationCLI" como única instancia para CLI (operación desde la consola)
    
    ```javascript
    import { MigrationCLI } from 'mysql2-migrations'

    // Use esta instancia para ejecutar migraciones desde consola solamente
    const db_query = new MigrationCLI({
        "host": "127.0.0.1",     // mysql dirección de hospedaje
        "port": 3306,            // mysql puerto del servidor
        "user": "root",          // mysql usuario con permisos para crear/alterar/eliminar tablas
        "password": "password",  // mysql contraseña
        "database": "test_db",   // mysql nombre de base de datos objetivo
        "table_migrations_name": "table_migrations_app",  // tabla a usar para registrar migraciones ejecutadas (minimo 2, maximo 60 caracteres, solo letras/numeros/guión bajo)
        "show_query": false,     // imprime la sentencia SQL ejecutada por cada migración (herramienta para depuración)
        "skip_migration_error": false, // continue ejecutando el resto mi migraciones cuando una consulta falla, esto puede ocultar errores reales, ejemplo: archivos de migraciones con consultas vacias en "down" o "up", errores de sintaxis en una consulta SQL especifica
        "show_depuration": true  // registro del objeto final retornado por el comando CLI (recomendado)
    });
    db_query.start();
    ```

    - 3. Crea el archivo "migrations_config_batch.js" en la carpeta "mysql2-migrations" con al siguiente configuración (añade tus credenciales aquí)
    - Usa la clase "MigrationBatch" como instancia reutilizable para Node (operación desde un archivo común js)
    
    ```javascript
    import { MigrationBatch } from 'mysql2-migrations'

    // Use esta instancia para ejcutar migraciones secuenciales
    // Los parametros(descripción) recibidos son iguales a los anteriores descritos en "MigrationCLI"
    const db_query = new MigrationBatch({
        host : "127.0.0.1",
        port : 3306,
        user : "root",
        password : "password",
        database : "test_db",
        table_migrations_name : "table_migrations_app",
        show_query : true,
        skip_migration_error : false,
        show_depuration : true
    })

    // exporta la instancia para usar desde otra libreria común o secuencia
    export default db_query

    // Ejemplo de uso en otra función:
    const params1 = {"command":"db_migrate_all","indexMigration":null,"nameFileMigration":null }
    await db_query.start(params1).then((result)=>{
        // hacer algo con el resultado
        return res.status(200).json(result)
    }).catch((e)=>{ 
        // hacer algo con el error
        res.status(500).json({"message":"Error al ejecutar una migración con mysql2-migrations"})
    })
    const params2 = {"command":"db_migrate","indexMigration":null,"nameFileMigration":"example_migration_file.js"}
    const result2 = await db_query.start(params2)
    
    const params3 = {"command":"db_rollback","indexMigration":2,"nameFileMigration":null }
    const result3 = await db_query.start(params3)
    console.log("resultado 2 de migración por lote:"+result2)
    console.log("resultado 3 de migración por lote:"+result3)
    
    // No cierre la piscina de conexiones si necesita reusarla continuamente; para reabrirla necesita otra instancia o reiniciar el ambiente.
    db_query.closePool(); // Cierre la piscina de conexiones de mysql2 despues de ejecutar las migraciones secuencialmente.

    ```

    - 4. Crea una subcarpeta "migrations" dentro de la carpeta "mysql2-migrations":

        - root_app/
            - mysql2-migrations/
                - migrations_config.js
                - migrations_config_batch.js
                - migrations/

    - 5. Añade los comandos en la configuración "scripts" del package.json:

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

# 🧩 Descripción de comandos para la instancia CLI  
    
- **db_create**       
    #### Crear archivo para migración: 
    ```javascript
    npm run db_create create_users_table
    ```
    <img width="1184" height="209" alt="db_create" src="https://github.com/user-attachments/assets/aa860ee4-f0e3-40ac-8a93-685256baed81" />

    ### Edita el archivo de migración con la sentencia para el evento "up" y "down" según sea necesario
    <img width="614" height="398" alt="edit migration" src="https://github.com/user-attachments/assets/89561c02-5e1f-4846-9b03-734b191f7ae5" />
    
- **db_migrate**
    #### Migrar el último archivo pendiente: 
    ```javascript
    npm run db_migrate
    ```
    <img width="767" height="485" alt="db_migrate" src="https://github.com/user-attachments/assets/23336f3a-500c-40af-ae90-243e25df3330" />

    #### Migrar un archivo por indice:
    ```javascript
    npm run db_migrate <index>
    ```
    <img width="930" height="220" alt="db_migrate_index" src="https://github.com/user-attachments/assets/ae28707f-f965-4694-921c-8fd3649967ea" />

- **db_migrate_all**  
    #### Migrar todos los archivos pendientes:
    ```javascript
    npm run db_migrate_all
    ```
    <img width="753" height="367" alt="db_migrate_all" src="https://github.com/user-attachments/assets/1330168f-44ae-478c-805a-88eea48408da" />

    ### Si ya existe:
    <img width="750" height="195" alt="db_migrate_all_2" src="https://github.com/user-attachments/assets/3f7904c6-3747-42c0-9e9b-f2c671db6050" />

- **db_rollback**
    #### Revertir la última migración: 
    ```javascript
    npm run db_rollback
    ```
    <img width="798" height="199" alt="db_rollback" src="https://github.com/user-attachments/assets/ab2ec33a-02b9-463f-8852-f269c17949e6" />

    #### Revertir la última migración por indice:
    ```javascript
    npm run db_rollback <index>
    ```
    <img width="937" height="209" alt="db_rollback_index" src="https://github.com/user-attachments/assets/ca92bf1f-49f1-4307-a8a4-9b3f3ebbe179" />

- **db_rollback_all**
    #### Revertir todas las migraciones: 
    ```javascript
    npm run db_rollback_all
    ```
    <img width="798" height="199" alt="db_rollback_all" src="https://github.com/user-attachments/assets/ab2ec33a-02b9-463f-8852-f269c17949e6" />

- **db_status**
    #### Verifica la integridad de las migraciones, verifica los indices de las migraciones ejecutadas y pendientes:
    - El `index` mostrado aquí es exactamente el argumento `<index>` usado por `db_migrate <index>` y `db_rollback <index>` (no se aplica compensación)
    ```javascript
    npm run db_status
    ```
    <img width="699" height="461" alt="db_status" src="https://github.com/user-attachments/assets/fd57173b-2b46-4527-9d4d-ae5fa8f6eb40" />

- **db_refresh**
    #### Revertir y rehacer todas las migraciones (PRECAUCIÓN: PERDIDA DE DATOS, No es recomendable): 
    ```javascript
    npm run db_refresh
    ```
    <img width="792" height="467" alt="db_refresh" src="https://github.com/user-attachments/assets/cc2a30be-65f0-42bf-9b4d-08961fb88a92" />

- **Puede también ejecutar migraciones "up" y "down" directamente**
    ### LAS MIGRACIONES DIRECTAS NO SE GUARDARÁN EN LA TABLA DE REGISTRO "table_migrations_app"
    ### No mezcle migraciones directas con migraciones registradas en la base de datos
    ### Use esta función solamente para ejecutar consultas(migraciones) que no serán registradas en la base de datos y que esta seguro no causarán problemas en el futuro.
    ### Este nombre de archivo es solo un ejemplo(ver imagen); No use marcas de tiempo, puede usar nombres sin formato, ejemplo: "direct_create_users_table.js"
    
    ### Ejemplo tipo "up":
    ```javascript
    node mysql2-migrations/migrations_config.js run direct_create_users_table.js up
    ```
    <img width="1158" height="275" alt="direct query" src="https://github.com/user-attachments/assets/71332575-8874-4ff0-8766-50f4cb78d374" />

    ### Ejemplo tipo "down":
    ```javascript
    node mysql2-migrations/migrations_config.js run direct_create_users_table.js down
    ```
    <img width="1175" height="110" alt="direct query down" src="https://github.com/user-attachments/assets/58d60c16-57d2-4cd2-93c0-5a82ab057a84" />

# 🧩 Descripción de comandos para la instancia por lotes (soporta comandos(parametros) esenciales contra la instancia CLI)

- **db_migrate**  
    #### Migrar el último archivo pendiente: 
    ```javascript
    const params = {"command":"db_migrate","indexMigration":null,"nameFileMigration":null }
    const result= await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="1227" height="359" alt="db_migrate" src="https://github.com/user-attachments/assets/3ac1db64-f087-4795-869d-629fb70ee803" />

    #### Migrar un archivo por indice: 
    ```javascript
    const params = {"command":"db_migrate","indexMigration": 15,"nameFileMigration":null }
    const result= await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="915" height="410" alt="db_migrate_index" src="https://github.com/user-attachments/assets/97f2758f-df7a-4436-b1c6-70788ba81d78" />

- **db_migrate_all**  
    #### Migrar todos los archivos pendientes:
    ```javascript
    const params = {"command":"db_migrate_all","indexMigration":null,"nameFileMigration":null }
    const result= await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="896" height="437" alt="db_migrate_all" src="https://github.com/user-attachments/assets/43b5fba7-ea65-4782-934f-be8a712ad01d" />

- **db_rollback**
    #### Revertir la última migración:
    ```javascript
    const params = {"command":"db_rollback","indexMigration":null,"nameFileMigration":null }
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="879" height="430" alt="db_rollback" src="https://github.com/user-attachments/assets/89616b79-0db2-4497-ada5-cfb7e91246e4" />

    #### Revertir la última migración por indice:
    ```javascript
    const params = {"command":"db_rollback","indexMigration":15,"nameFileMigration":null }
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="877" height="426" alt="db_rollback_index" src="https://github.com/user-attachments/assets/8d3d25ca-cb79-4beb-8692-edf85cec516c" />

- **db_rollback_all**
    #### Revertir todas las migraciones:
    ```javascript
    const params = {"command":"db_rollback_all","indexMigration":null,"nameFileMigration":null }
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="879" height="430" alt="db_rollback_all" src="https://github.com/user-attachments/assets/89616b79-0db2-4497-ada5-cfb7e91246e4" />

- **db_status**
    #### Verifica la integridad de las migraciones, verifica los indices de las migraciones ejecutadas y pendientes:
    - El `index` mostrado aquí es exactamente el argumento `<index>` usado por `db_migrate <index>` y `db_rollback <index>` (no se aplica compensación)
    ```javascript
    const params = {"command":"db_status","indexMigration":null,"nameFileMigration":null }
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="862" height="419" alt="db_status" src="https://github.com/user-attachments/assets/b7056e3b-7aa2-4b71-a692-32c3a3f57e7d" />

- **db_refresh**
    #### Revertir y rehacer todas las migraciones (PRECAUCIÓN: PERDIDA DE DATOS, No es recomendable):
    ```javascript
    const params = {"command":"db_refresh","indexMigration":null,"nameFileMigration":null }
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="914" height="457" alt="db_refresh" src="https://github.com/user-attachments/assets/adae80b4-65c7-445d-9d8c-9d7dbecdf30b" />

- **Puede también ejecutar migraciones "up" y "down" directamente**
    ### LAS MIGRACIONES DIRECTAS NO SE GUARDARÁN EN LA TABLA DE REGISTRO "table_migrations_app"
    ### No mezcle migraciones directas con migraciones registradas en la base de datos
    ### Use esta función solamente para ejecutar consultas(migraciones) que no serán registradas en la base de datos y que esta seguro no causarán problemas en el futuro.
    ### Este nombre de archivo es solo un ejemplo(ver imagen); No use marcas de tiempo, puede usar nombres sin formato, ejemplo: "directo_crear_tabla_usuarios.js"
    
    ### Ejemplo tipo "up":
    ```javascript
    const params = {"command":"db_migrate","indexMigration":null,"nameFileMigration":"directo_crear_tabla_usuarios.js"}
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="886" height="331" alt="direct query up" src="https://github.com/user-attachments/assets/548e7f9d-b4b8-4225-9cb1-b8470c77fc17" />

    ### Ejemplo tipo "down":
    ```javascript    
    const params = {"command":"db_rollback","indexMigration":null,"nameFileMigration":"directo_crear_tabla_usuarios.js"}
    const result = await db_query.start(params)
    console.log('resultado de migración por lote:'+result)
    ```
    <img width="873" height="371" alt="direct query down" src="https://github.com/user-attachments/assets/99a182ca-83d7-4f26-a854-4c63e1f8a0e4" />

# 🔥 Otros

- Ayuda
```javascript
npx mysql2-migrations help
```
<img width="1219" height="571" alt="help" src="https://github.com/user-attachments/assets/5a397d14-8a7c-4f8f-8059-ff90c8cf1909" />
