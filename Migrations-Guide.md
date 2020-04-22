A step by step guide to TypeORM migrations.

> [SEEDING is being done through migration files, **DO NOT** use typeorm-dev on production to migrate]

At the time of writing, our database has synchronize enabled, so all migrations for changes to schema and entities/tables are being automated. However, this leads to data loss as the automated migrations often take the simplest approach of dropping and creating a new table. This page will instruct you on how to use migrations for this project once data persistence becomes important.

|Table of Contents     |
|:-------------------- |
| [Step 1](#step-1)    |
| [Step 2](#step-2)    |
| [Step 3](#step-3)    |
| [Step 4](#step-4)    |
| [Step 5](#step-5)    |
| [Step 6](#step-6)    |

## Step 1

Turn off synchronize in production config. We have to disable automated migration to prevent data loss on changes. Do NOT turn it back on unless you're really, _REALLY_ sure it's fine.

Edit [src/ormconfig.ts](https://github.com/Lambda-School-Labs/story-squad-be/blob/master/src/ormconfig.ts) for the object with `name: 'default',` and change `synchronize: true,` to `synchronize: false,`.

## Step 2

Stop any local server (ran using `yarn dev`)*, and make the changes to [entity](https://github.com/Lambda-School-Labs/story-squad-be/wiki/database#entity) files. Add, update, and delete tables, columns, and constraints.

\* alternatively repeat Step 1 and disable `synchronize` for the `'development'` config

_See an example below, or [move to Step 3](#step-3)_

#### Example:
Given an entity `Submission.ts` which has an id and [data URI](https://en.wikipedia.org/wiki/Data_URI_scheme) image:
```
import { Entity, Column, PrimaryGeneratedColumn} from 'typeorm';

@Entity()
class Submission {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    image: string;
}

export { Submission };
```
I now want users to submit up to 3 images, so I edit the entity to:
```
import { Entity, Column, PrimaryGeneratedColumn} from 'typeorm';

@Entity()
class Submission {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    image1: string;

    @Column({nullable: true})
    image2: string;

    @Column({nullable: true})
    image3: string;
}

export { Submission };
```

## Step 3

Generate a migration for your entity changes. TypeORM will connect to the database, compare it with the current Entity files, and generate a series of SQL queries to get the database to match the new entity schema.

Use the command `yarn typeorm-dev migration:generate -n my-migration-name-here`

_See an example below, or [move to Step 4](#step-4)_

#### Example:

Continuing the [example from Step 2](#example), running the command created `src/database/migration/1580345110163-my-migration-name-here.ts`

```
import {MigrationInterface, QueryRunner} from "typeorm";

export class myMigrationNameHere1580345110163 implements MigrationInterface {
    name = 'myMigrationNameHere1580345110163'

    public async up(queryRunner: QueryRunner): Promise<any> {
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image1" character varying`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image2" character varying`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image3" character varying`, undefined);
    }

    public async down(queryRunner: QueryRunner): Promise<any> {
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image3"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image2"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image1"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image" character varying`, undefined);
    }

}
```

## Step 4

Read and edit the generated migration to prevent data loss. TypeORM will often drop and create new tables/columns instead of renaming. See the [queryRunner documentation](https://github.com/typeorm/typeorm/blob/master/docs/migrations.md#using-migration-api-to-write-migrations) for making manual changes, and be mindful of issues (for example, generating a migration after renaming a table will break it's foreign key constraint).

_See an example below, or [move to Step 5](#step-5)_

#### Example:

Continuing the [example from Step 3](#example-1), I edit the `up` method to keep the data from the "image" column in "image1" by replacing:

```
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image1" character varying`, undefined);
```

with:

```
        await queryRunner.renameColumn('submission', 'image', 'image1')
```

I make a similar, but reversed change to the `down` method. The resulting file now looks like this:

```
import {MigrationInterface, QueryRunner} from "typeorm";

export class myMigrationNameHere1580345110163 implements MigrationInterface {
    name = 'myMigrationNameHere1580345110163'

    public async up(queryRunner: QueryRunner): Promise<any> {
        await queryRunner.renameColumn('submission', 'image', 'image1')
        await queryRunner.query(`ALTER TABLE "submission" ADD "image2" character varying`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" ADD "image3" character varying`, undefined);
    }

    public async down(queryRunner: QueryRunner): Promise<any> {
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image3"`, undefined);
        await queryRunner.query(`ALTER TABLE "submission" DROP COLUMN "image2"`, undefined);
        await queryRunner.renameColumn('submission', 'image1', 'image')
    }

}
```

## Step 5

Run the migration to update the database.

Use the command `yarn typeorm-dev migration:run`

Afterwards you can double-check by making TypeORM generate a new migration. If everything worked, nothing will be created and the console will output: `No changes in database schema were found - cannot generate a migration. To create a new empty migration use "typeorm migration:create" command`. If it did create a new file, this may indicate something wrong with your previous migration, or something wrong with TypeORM (renaming postgreSQL tables with foreign keys generates incorrect migrations). If so, you should `migration:revert` and rethink your migration or schema changes.

Use the command `yarn typeorm-dev migration:generate -n checking-previous-migration`

## Step 6

After running the migration and ensuring both TypeORM and the database are working as expected, run the migration on the staging environment. This will require the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).

Use the commands: 
```
heroku login
```
Replace `your-review-app-name` with the name of your staging review app. See the Staging/QA page for instructions.
```
heroku run yarn typeorm migration:run -a your-review-app-name
```

Additionally, you can directly connect to the database with a postgreSQL client, like [pgAdmin](https://www.pgadmin.org/). To get connection information, use the command: `heroku run yarn connection -a your-review-app-name`.