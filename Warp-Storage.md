MyWarp stores warps in a relational database. By default MySQL, MariaDB, H2 and SQLite 3.8.7.2 (or newer) are supported.

## Prerequisites

MyWarp uses a highly normalized database layout to eliminate record duplicates. It is managed using FlyWay. When first using MyWarp, the schema (if supported) and MyWarp's table structure will be automatically created. If an update requires changes within the table structure, these changes will be automatically made when installing the update.

Unfortunately this behaviour requires that **no manual changes** are made at MyWarp's table structure. On shared databases it is recommended to use **a dedicated schema for MyWarp**, and for MyWarp only.

## Configuration

### Bukkit

>**Note:** Until versions for Minecraft 1.11, CraftBukkit and Spigot bundled SQLite 3.7.2 witch was release in 2010. Unfortunately this version lacks support for transactions and **cannot be used** by MyWarp. If are running CraftBukkit and Spigot with versions older than 1.11 and want to use an embedded database, consider H2.

The database can be altered in the configuration-file. By default a H2 database within MyWarp's plugin folder is used.

| Configuration Node | Effect |
| ---- | ---- |
| `storage.url` | The JDBC connection URL of the database to use (see below). |
| `storage.schema` | The schema to be used within the database (ignored of the database does not support schemas). |
| `storage.user` | The user used to authenticate with the database (ignored of the database does not support authentication). |
| `storage.password` | The password used to authenticate with the database (ignored of the database does not support authentication). |
| `storage.properties` | Additional properties passed to the database. See [below](#storageproperties).  |

Once all information have been entered, (re)start the server. MyWarp will try to connect with the database using the provided configuration. If the connection fails or MyWarp is unable to correctly initialize its table structure, an error message is displayed and MyWarp will be disabled.

#### JDBC Connection URLs
The JDBC connection URL connects the Java Virtual Machine with the database management system. This section should give a quick overview over the different URLs required for supported databases. Please refer to the official documentations for more information on the required format, additional connection properties etc.:

| Database | URL Example | Notes |
| ---- | ---- | ---- |
| [MySQL](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html) | `jdbc:mysql://localhost/` | Use the `storage.schema` configuration instead of adding the schema to the URL. |
| [MariaDB](https://mariadb.com/kb/en/mariadb/about-mariadb-connector-j/#using-the-driver) | `jdbc:mariadb://localhost/` | Use the `storage.schema` configuration instead of adding the schema to the URL.<br/>By default, Bukkit does not bundle a driver for MariaDB and the MySQL configuration should be used. |
| [SQLite](https://github.com/xerial/sqlite-jdbc#how-to-specify-database-files) | `jdbc:sqlite:path/to/file.sqlite` | As noted above, SQLite on Bukkit is not usable as warp storage unless the bundled driver is manually updated. |
| [H2](http://www.h2database.com/html/features.html#database_url) | `jdbc:h2:path/to/file` | The file extension is added automatically in embedded mode. Use the `storage.schema` configuration instead of adding the schema to the URL.<br/>If you need to edit the database manually, H2 bundles a [fully-featured GUI editor](http://www.h2database.com/html/quickstart.html#h2_console). |

#### `storage.properties`

In some rare cases you may want to specify additional properties for the database connection. This can be done by using the `storage.properties` option by specify the required option as key-value pairs like so:
```YAML
storage:
  properties:
    autoReconnect: true
    useSSL: false
```
Note that MyWarp will not validate this options at all, but pass them directly to the database. As such, available properties depend on the used database.

## Migrating
If you want to change from one database system to another and wish to keep existing warps, MyWarp can do the migration for you. Just configure the new database as described above and use the following command:

|Command|Permission|
|----|----|
| `/warp import current <configuration>` | `mywarp.cmd.import` |

> **Note:** `schema`, `user` and `password` are only required if the database management system supports them.

The command will connect to the given database (which should be the old one) using the given configuration and try to import all warps into the currently configured database. Already existing warps will be skipped.

### Migrating from versions prior to 3.0
To migrate from versions prior to 3.0 use the command below. Please note that currently there is **no way to downgrade** to older versions from 3.0.

|Command|Permission|
|----|----|
|`/warp import legacy [-t:table-to-import] <configuration>` | `mywarp.cmd.import` |

> **Note:** If you omit `-t` the import will default to `warpTable` which was the default table name in MyWarp 2.

This migration will import all compatible warps into the new database while converting all player names to UUIDs. Names that do not have a matching UUID will be skipped, as will warps that lie on a world that is not present on the server when importing. All skips are logged to the console.

### Database configurations

#### Bukkit
On Bukkit, the configuration requires the following format:

    jdbc:<engine>://[<username>[:<password>]@]<host>[//<database>]

> **Note:** `schema`, `user` and `password` are only required if the database management system supports them.

For example, to import from an H2 database in MyWarp's plugin folder you would need to use:

    jdbc:h2://my_user:my_password@/full/path/to/your/server/plugins/MyWarp/warps//mywarp