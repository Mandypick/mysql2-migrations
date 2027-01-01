# Mysql2 Migrations via CLI and Batch :: Module-type projects :: v4.1.0
- Create and manage migrations through CLI and batch with mysql2 in module-type repositories.

# ⚠️ Warning
- This package must be used with ESM syntax ("import"/"export"), not CommonJS ("require")
- Set "type":"module" in package.json

# ✨ Basic operation
- With this library, using inputs (CLI) or parameters (functions), you can create and run module-type (.js) migration files that contain the "up", "down" and "description" properties.
The name of each migration file starts with a timestamp, which is used to register it in the migrations control table of the project database.
If the "up" or "down" event is empty, the timestamp is registered in the table and the output or response reports a successful migration with warnings.
If mysql2 fails to run the query, the error message is returned.

# ⚙️ Setup

#### 📌 Step 1

- Install dependencies
- First, you should install the "mysql2" dependency in your project

```console
npm i mysql2
npm i mysql2-migrations
```

#### 📌 Step 2
- Run the script to add the configuration files to the environment (remember: when it finishes, add your credentials to the migration class instance)
    
```console
npx mysql2-migrations init
```
- Sample output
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

### 📌 Step 3 (Optional: configure the environment yourself)
    
#### 1. Create a folder named "mysql2-migrations" in the root of the environment
#### 2. Create a "migrations_config.js" file in the "mysql2-migrations" folder with the following configuration (add your credentials here)
- Use the "MigrationCLI" class as the only instance for CLI (console operation)
    
```javascript
import { MigrationCLI } from 'mysql2-migrations'

// Use this instance to run migrations from the console only
const db_query = new MigrationCLI({
    "host": "127.0.0.1",     // MySQL host address
    "port": 3306,            // MySQL server port
    "user": "root",          // MySQL user with permissions to create/alter/drop tables
    "password": "password",  // MySQL password
    "database": "test_db",   // target database name
    "table_migrations_name": "table_migrations_app",  // table used to register executed migrations (min 2, max 60 characters; only letters, numbers and underscore)
    "show_query": false,     // prints the SQL statement run by each migration (debugging tool)
    "skip_migration_error": false, // keeps running the remaining migrations when a query fails; this can hide real errors, for example: migration files with empty queries in "down" or "up", syntax errors in a specific SQL query
    "show_depuration": true  // logs the final object returned by the CLI command (recommended)
})

db_query.start()
```

#### 3. Create the "migrations_config_batch.js" file in the "mysql2-migrations" folder with the following configuration (add your credentials here)
- Use the "MigrationBatch" class as a reusable instance for Node (operation from a regular js file)
    
```javascript
import { MigrationBatch } from 'mysql2-migrations'
// Use this instance to run sequential migrations
// The parameters are the same as those described above for "MigrationCLI"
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

// export the instance to use it from another common library or sequence
export default db_query
```

#### 4. Create a "migrations" subfolder inside the "mysql2-migrations" folder:

- root_app/
    - mysql2-migrations/
        - migrations_config.js
        - migrations_config_batch.js
        - migrations/

#### 5. Add the commands to the "scripts" property of package.json (Optional):
- The commands (scripts in package.json) are only shortcuts; if you want to prioritize application security, you can type the full instruction in the console.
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
- These commands are added automatically in step 2.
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

# 📦 Command description for the CLI console instance (MigrationCLI)
    
## 🛠️ **db_create**       
#### Create a migration file:
```console
npm run db_create create_users_table
```
- Sample output
```text
 >> File Migration: 1798739407667_create_users_table.js Path: C:\Users\user\source\repos\test\mysql2-migrations\migrations <<
HOSTNAME Command  >> CREATE <<  Finished!
mysql2-migrations log:  { status: true, file_name: '1798739407667_create_users_table.js' }
```
- Error output when writing a file name with a disallowed character
```text
HOSTNAME Migration file name can contain alphabets, numbers, hyphen or underscore and max 200 characters!
HOSTNAME Command  >> CREATE <<  Finished!
mysql2-migrations log:  {
  status: false,
  error: ' Migration file name can contain alphabets, numbers, hyphen or underscore and max 200 characters!'
}
```

### Edit the generated migration file and add the statements for the "up" and "down" events as needed; you can also add a description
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
#### Migrate the last pending file: 
```console
npm run db_migrate
```
- Sample output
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

#### Migrate a file by index:
```console
npm run db_migrate <index>
```
- Sample output
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE TO INDEX <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```

## 🛠️ **db_migrate_all**  
#### Migrate all pending files:
```console
npm run db_migrate_all
```
- Sample output
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```
#### If it already exists:
- Sample output
```text
Warning Already exist migration for index: 0 1798739407667_create_users_table.js
HOSTNAME Info:  No more querys UP to running!
HOSTNAME Command  >> MIGRATE ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys UP to running!' }
```

## 🛠️ **db_rollback**
#### Revert the last migration: 
```javascript
npm run db_rollback
```
- Sample output
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

#### Revert the last migration by index:
```javascript
npm run db_rollback <index>
```
- Sample output
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK TO INDEX <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

## 🛠️ **db_rollback_all**
#### Revert all migrations: 
```javascript
npm run db_rollback_all
```
- Sample output
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```

## 🛠️ **db_status**
#### Check migration integrity and the indexes of executed and pending migrations:
- The `index` shown here is exactly the `<index>` argument used by `db_migrate <index>` and `db_rollback <index>` (no offset is applied)
- Statuses can be: "MIGRATED", "PENDING", "UNDEFINED"
- Warnings can be: "FILE-NO-FOUND","EVENT-UP-EMPTY","EVENT-DOWN-EMPTY"
```javascript
npm run db_status
```
- Sample output, in this case with deliberately caused errors: a migration record without a file and two migrations with the same timestamp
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
#### Revert and redo all migrations (CAUTION: DATA LOSS, not recommended): 
```javascript
npm run db_refresh
```
- Sample output
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Command  >> ROLLBACK ALL <<  Finished!
mysql2-migrations log:  { status: true, message: 'No more querys DOWN to running!' }
```
- Sample error output where the migration file does not exist but the record does
```text
mysql2-migrations log:  {
  status: false,
  type: 'down',
  warning: 'Event type down is empty?',
  error: 'Migration file or event type in 1798739407668 no found!, remove the timestamp from the table_migrations_app table or recover the file in the migrations folder or verify the property down in the migration file!'
}
```
- Sample error output where a duplicated query exists in two files with the same timestamp
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Info:  No more querys DOWN to running!
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 0 Description: Description of migration: 1798739407667
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: 1 Description: Description of migration: 1798739407667
HOSTNAME Failed Query! UP, message: Table 'users' already exists
mysql2-migrations log:  { status: false, error: "Table 'users' already exists" }
```

## ℹ️ **You can also run "up" and "down" migrations directly**
#### DIRECT MIGRATIONS WILL NOT BE SAVED IN THE "table_migrations_app" RECORD TABLE (this table stores the timestamps of each migration file in order)
#### It is recommended not to mix direct migrations with those registered in the database
#### Use this feature only to run migrations (queries) that will not be registered in the database and that you are sure will not cause problems in the future.
#### Please do not use timestamps in file names; you can use names in this format, for example: "direct_create_users_table.js"
    
### ✅ Example of type "up":
```console
node mysql2-migrations/migrations_config.js run direct_create_users_table.js up
```
- Sample output for a successful direct "up" query
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: true, message: 'Direct query executed successfully!' }
```

- Sample output for an unsuccessful direct "up" query (this message varies by error)
```text
HOSTNAME Dispatch:  Type: UP Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Failed Query! UP, message: Table 'users' already exists
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: false, error: "Table 'users' already exists" }
```

### ✅ Example of type "down":
```console
node mysql2-migrations/migrations_config.js run direct_create_users_table.js down
```
- Sample output for a successful direct "down" query
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: -1 Description: Description of migration: 1798739407888
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: true, message: 'Direct query executed successfully!' }
```
- Sample output for an unsuccessful direct "down" query (this message varies by error)
```text
HOSTNAME Dispatch:  Type: DOWN Query:  no show  Index: -1 Description: Description of migration: 1798739407667
HOSTNAME Failed Query! DOWN, message: Unknown table 'test_db.users'
HOSTNAME Command  >> DIRECT STRING QUERY <<  Finished!
mysql2-migrations log:  { status: false, error: "Unknown table 'test_db.users'" }
```

# 🧩 Command description for the batch instance (MigrationBatch) 
### Batch migrations support the essential commands (parameters) of the CLI instance.

#### You can use the batch instance to run migrations through an HTTPS request or sequentially from another function
#### The parameters it receives are: {"command":"db_migrate","indexMigration":0,"nameFileMigration":"example_migration_file.js"}, combined as needed
- In a request
```javascript
const params1 = {"command":"db_migrate_all"}
await db_query.start(params1).then((result)=>{
    // do something with the result
    return res.status(200).json(result)
}).catch((e)=>{ 
    // do something with the error
    res.status(500).json({"message":"Error running a migration with mysql2-migrations"})
})

// Do not close the connection pool if you need to keep reusing it; to reopen it you need another instance or a restart of the environment.
db_query.closePool(); // Close the mysql2 connection pool after running the migrations sequentially.
```
- In other functions
```javascript
// example of a direct migration
const params1 = {"command":"db_migrate","nameFileMigration":"example_migration_file.js"}
const result1 = await db_query.start(params1)
console.log("batch migration result 1:", result1)
    
// example of a rollback by index
const params2 = {"command":"db_rollback","indexMigration":2}
const result2 = await db_query.start(params2)
console.log("batch migration result 2:", result2)

// Do not close the connection pool if you need to keep reusing it; to reopen it you need another instance or a restart of the environment.
db_query.closePool(); // Close the mysql2 connection pool after running the migrations sequentially to free resources.
```

## 🛠️ **db_migrate**  
#### Migrate the last pending file: 
```javascript
const params = {"command":"db_migrate"}
const result= await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful query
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
#### Migrate a file by index: 
```javascript
const params = {"command":"db_migrate","indexMigration":0}
const result= await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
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
#### Migrate all pending files:
```javascript
const params = {"command":"db_migrate_all"}
const result= await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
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

- Response for an unsuccessful migration, in this case already applied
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
- Response for a successful migration with warnings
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
#### Revert the last migration:
```javascript
const params = {"command":"db_rollback"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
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
- Response for an unsuccessful migration, in this case there are no registered migrations yet; the response varies by case
```text
{
	"status": false,
	"type": "down",
	"message": "No migrations registered!",
	"command": ">> ROLLBACK - BATCH <<"
}
```

#### Revert a migration by index:
```javascript
const params = {"command":"db_rollback","indexMigration":0}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration; the response varies by case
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
- Response for an unsuccessful migration; the response varies by case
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
#### Revert all migrations:
```javascript
const params = {"command":"db_rollback_all"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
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
#### Compare files with records and check the "up" and "down" properties, migration status and indexes:
- The `index` shown here is exactly the parameter used in "indexMigration" (no offset is applied)
- Los estados pueden ser: "MIGRATED", "PENDING", "UNDEFINED"
- Las advertencias pueden ser: "FILE-NO-FOUND","EVENT-UP-EMPTY","EVENT-DOWN-EMPTY"
```javascript
const params = {"command":"db_status"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful request with conflicting files, errors or observations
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
#### Revert and redo all migrations (CAUTION: DATA LOSS, not recommended):
```javascript
const params = {"command":"db_refresh"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful request with warnings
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

## ℹ️ **You can also run "up" and "down" migrations directly**
#### DIRECT MIGRATIONS WILL NOT BE SAVED IN THE "table_migrations_app" RECORD TABLE (this table stores the timestamps of each migration file in order)
#### It is recommended not to mix direct migrations with those registered in the database
#### Use this feature only to run migrations (queries) that will not be registered in the database and that you are sure will not cause problems in the future.
#### Please do not use timestamps in file names; you can use names in this format, for example: "direct_create_users_table.js"
    
### ✅ Example of type "up":

```javascript
const params = {"command":"db_migrate","nameFileMigration":"direct_create_users_table.js"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
```text
{
	"status": true,
	"message": "Direct query executed successfully!",
	"event": {
		"description": "Direct migration to create users",
		"query": " no show ",
		"index": -1
	},
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

- Response for an unsuccessful migration; the response varies by case
```text
{
	"status": false,
	"error": "Table 'users' already exists",
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

### ✅ Example of type "down":
```javascript    
const params = {"command":"db_rollback","nameFileMigration":"direct_create_users_table.js"}
const result = await db_query.start(params)
console.log("batch migration result:", result)
```
- Response for a successful migration
```text
{
	"status": true,
	"message": "Direct query executed successfully!",
	"event": {
		"description": "Direct migration to create users",
		"query": " no show ",
		"index": -1
	},
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

- Response for an unsuccessful migration; the response varies by case
```text
{
	"status": false,
	"error": "Unknown table 'test_db.users'",
	"command": ">> DIRECT STRING QUERY - BATCH <<"
}
```

# 🔥 Help

#### To get a quick list of commands, type in the console: 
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

## 💡 Usage recommendations
- Do not commit credentials to the repository: read them from environment variables (`process.env`) in `migrations_config.js` and `migrations_config_batch.js`.
- Do not commit real credentials to the repository. The values `root`, `password` y `test_db` in this guide are placeholders.
- Keep the generated timestamp-prefixed filenames. Never reuse a timestamp for two migrations.
- Back up the database before using `db_rollback_all` or `db_refresh`.
- Avoid `db_refresh` and `down` in environments with important data unless you have a verified backup.
- Keep `skip_migration_error` set to `false`, especially in production.
- In batch responses, do not check only `status`: also check `warnings_events` and each item in `events`.
- On a server, do not call `closePool()` inside every request; call it when the application shuts down.
- If you expose migrations over HTTPS, protect the route with authentication and authorization, and do not take `command` or `nameFileMigration` directly from the client.
- Run `npm run db_status` before applying changes, and review the statuses `MIGRATED`, `PENDING` y `UNDEFINED`, and any warnings.
- `closePool()` releases the connection pool; do not call it while you still need to reuse the same instance.
- Example results are illustrative; check `status`, `events` y `warnings_events` instead of relying on the exact wording of messages.

## 🎯 Thank you for using this library
