MyWarp uses either SQLite or MySQL to store warps. Both implementations are fast and should work for all sizes of warp networks, which one you choose depends entirely on your needs and preferences.

## SQLite
SQLite is the default way of storing warps. If you want to use SQLite, just make sure that MySQL is not enabled:

| Configuration Node | Effect |
| ---- | ---- |
| `mysql.enabled` | Whether MySQl should be used. If _not_ enabled, SQLite will be used. |

The SQLite database will be created in the plugins's data folder, usually named _mywarps.db_.

### SQLite database layout
MyWarp database layout is highly normalized and used multiple tables. It is automatically updated when needed by relying on FlyWay.

Please note that, when running MyWarp for the first time, the database must be empty.

## MySQL
If you want to use MySQL you need to enable it in the `mysql` section in config-file and provide all informations needed to connect to the database-server:

| Configuration Node | Effect |
| ---- | ---- |
| `mysql.enabled` | Whether MySQl should be used. If _not_ enabled, SQLite will be used. |
| `mysql.dsn` | The [data source name](https://de.wikipedia.org/wiki/Data_Source_Name), e.g. 'jdbc:mysql://localhost/mywarp'. It must include the database to use. |
| `mysql.username` | The name of the MySQL user used to connect to the database. |
| `mysql.password` | The password of this MySQL user. |

> **Attention:** MyWarp manages its scheme automatically by relying on FlyWay. It is recommended to use a separated database for MyWarp only because MyWarp will create multiple tables.

Once you have entered all informations, (re)start your server. MyWarp will try to connect with the database using the provided informations. If it cannot connect (mostly because the informations are not correct) you will see an error message in the console and MyWarp will disable itself.

### MySQL database layout
MyWarp database layout is highly normalized and used multiple tables. It is automatically updated when needed by relying on FlyWay.

Please note that, when running MyWarp for the first time, the database must be empty.

## Migrating
If you want to change from SQLite to MySQL or vice-versa and wish to keep existing warps, MyWarp can do the migration for you. Just configure the new database as described above and use the following command:

|Command|Permission|
|----|----|
|`/warp import sqlite [path/to/sqlite/db]`|`mywarp.admin.import` |
|`/warp import mysql [dsn] [username] [password]`|`mywarp.admin.import` |

> **Note:** The path is parsed relatively to MyWarp's data-folder.

The command will connect to the given database (which should be the old one) using the informations provided in the configuration-file and try to import all warps into the new database. Already existing warps will be skipped.

### Migrating from versions prior to 3.0
To migrate from versions prior to 3.0 with used a completely different database layout use the commands below. Please note that currently there is **no way to downgrade** to older versions from 3.0.

|Command|Permission|
|----|----|
|`/warp import pre3-sqlite [path/to/sqlite/db]` | `mywarp.admin.import` |
|`/warp import pre3-mysql [dsn] [username] [password] [tableName]` | `mywarp.admin.import` |

> **Note:** The path is parsed relatively to MyWarp's data-folder.

This migration will import all compatible warps into the new database while converting all player names to UUIDs. Names that do not have a matching UUID will be skipped, as will warps that lie on a world that is not present on the server when importing. All skips are logged to the console.
