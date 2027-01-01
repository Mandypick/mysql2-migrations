# AGENTS.md — mysql2-migrations (v4.1.0)

Guide for AI agents that use this library in a project or edit its documentation. Full reference: [README.en.md](README.en.md) (English), [README.es.md](README.es.md) (Spanish).

## What it is
MySQL migrations on top of `mysql2`, run from the CLI (`MigrationCLI`) or from code (`MigrationBatch`).

## Hard rules
- ESM only (`import`/`export`, `"type": "module"`). Never use `require`.
- Install both `mysql2` and `mysql2-migrations`.
- **Ask the user for explicit confirmation before** `db_refresh`, `db_rollback_all`, `db_rollback`, or any direct `down` query: they can destroy data.
- `npx mysql2-migrations init` **overwrites the current configuration**. Check whether `mysql2-migrations/` exists before running it.
- Never hardcode or commit real credentials; use `process.env`.
- Do not set `skip_migration_error: true` to make a failing migration pass.
- Do not rename or delete an already registered migration file, and do not edit the migrations table by hand without the user's approval.

## Project layout
```text
root_app/
  package.json
  mysql2-migrations/
    migrations_config.js        # MigrationCLI instance, ends with db_query.start()
    migrations_config_batch.js  # MigrationBatch instance, default export
    migrations/                 # <timestamp>_<name>.js
```

## Configuration
```javascript
import { MigrationBatch } from 'mysql2-migrations'

const db_query = new MigrationBatch({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT ?? 3306),
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    table_migrations_name: 'table_migrations_app', // 2-60 chars: letters, numbers, underscore
    show_query: false,
    skip_migration_error: false,
    show_depuration: true
})

export default db_query
```
`MigrationCLI` takes the same options. The library's examples do not load `.env` files by themselves; the variables must already be in the environment.

## Migration files
Create them with `npm run db_create <name>` (letters, numbers, hyphen, underscore; max 200 characters). Do not invent timestamps.
```javascript
export default {
    "description": "Create users table",
    "up": `
        CREATE TABLE users (
            user_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
            name VARCHAR(100) NOT NULL,
            PRIMARY KEY (user_id)
        )
    `,
    "down": "DROP TABLE users"
}
```
- Write one SQL statement per event, and always provide a `down` that reverses `up`.
- An empty `up`/`down` is still registered and reported as success with a warning.

## Commands
| Task | CLI | Batch `start()` argument |
|---|---|---|
| Create file | `npm run db_create <name>` | not available |
| Status | `npm run db_status` | `{command: "db_status"}` |
| Apply last pending | `npm run db_migrate` | `{command: "db_migrate"}` |
| Apply by index | `npm run db_migrate <index>` | `{command: "db_migrate", indexMigration: 0}` |
| Apply all | `npm run db_migrate_all` | `{command: "db_migrate_all"}` |
| Revert last | `npm run db_rollback` | `{command: "db_rollback"}` |
| Revert by index | `npm run db_rollback <index>` | `{command: "db_rollback", indexMigration: 0}` |
| Revert all | `npm run db_rollback_all` | `{command: "db_rollback_all"}` |
| Revert and redo all | `npm run db_refresh` | `{command: "db_refresh"}` |
| Direct up (not registered) | `node mysql2-migrations/migrations_config.js run <file> up` | `{command: "db_migrate", nameFileMigration: "<file>"}` |
| Direct down (not registered) | `node mysql2-migrations/migrations_config.js run <file> down` | `{command: "db_rollback", nameFileMigration: "<file>"}` |

Help: `npx mysql2-migrations help`.

## Recommended workflow
1. Run `db_status` and resolve any warning first.
2. Create the file with `db_create`, then write `up` and `down`.
3. Apply it on a development database with `db_migrate_all`.
4. Run `db_status` again to confirm.

## Reading results (batch)
```javascript
import db_query from './mysql2-migrations/migrations_config_batch.js'

try {
    const result = await db_query.start({ command: 'db_migrate_all' })
    console.log(JSON.stringify(result, null, 2))
} finally {
    db_query.closePool() // only in one-off scripts, not per request in a server
}
```
- `status: true` does not guarantee a clean run. Check `events[].warning` and `warnings_events[]` (an item there may have `status: false`).
- Failures may appear in `error`, `message`, or `warnings_events[].warning`.
- `db_status` nests `warnings_events`, `warnings_registered` and `warnings_repeated` inside `events`.
- `db_refresh` returns `{status, down, up, command}`.
- Direct queries return `event` (singular) and `index: -1`.

## Status values and warnings
- Status: `MIGRATED`, `PENDING`, `UNDEFINED`.
- `FILE-NO-FOUND` (spelled this way by the library): a registered timestamp has no file. Recover the file.
- `EVENT-UP-EMPTY` / `EVENT-DOWN-EMPTY`: empty event.
- Repeated timestamp: remove the newer copy and recreate it with `db_create`.
- `index` from `db_status` is the exact value for `<index>` / `indexMigration` (starts at 0).

## Direct queries
Use only for one-off queries that must not be tracked. Name files without a timestamp (e.g. `direct_create_users_table.js`) and do not mix them with registered migrations.

## Editing the documentation
Keep `README.es.md` and `README.en.md` aligned section by section. Do not translate identifiers, commands, or literal library output (including its spelling, e.g. `querys`, `Executig`).
