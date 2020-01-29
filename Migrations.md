A step by step guide to TypeORM migrations. 

At the time of writing, our database has synchronize enabled, so all migrations for changes to schema and entities/tables are being automated. However, this leads to data loss as the automated migrations often take the simplest approach of dropping and creating a new table. This page will instruct you on how to use migrations for this project once data persistence becomes important.

## Step 1

Turn off synchronize in production config. We have to disable automated migration to prevent data loss on changes. Do NOT turn it back on unless you're really sure it's fine. Once disabled, it should stay disabled for all future changes.

Edit [src/ormconfig.ts](https://github.com/Lambda-School-Labs/story-squad-be/blob/master/src/ormconfig.ts) for the object with `name: 'default',` and change `synchronize: true,` to `synchronize: false,`.

## Step 2

Stop any local server (ran using `yarn dev`)*, and make the changes to [entity](https://github.com/Lambda-School-Labs/story-squad-be/wiki/database#entity) files. Add, update, and delete tables, columns, and constraints. When finished generate a new migration (`yarn typeorm-dev migration:generate -n my-migration-name-here`)

\* alternatively disable `synchronize` for the `development` config