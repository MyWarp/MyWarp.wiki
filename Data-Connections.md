MyWarp uses either SQLite or MySQL to save warps, while SQlite is the default. Both implementations are fast and should work for all sizes of warp networks, so which one you choose depends entirely on your needs and preferences.

## SQLite
As sad above, SQLite is the default way of saving warps. If you want to use SQlite, just make sure that MySQL is not enabled:

    mysql:
      enabled: false

The SQLite database will be created in the plugins's data folder, usually named _warps.db_.

### SQLite database layout
MyWarp will create one table named _warpTable_ that contains all the warps with there specific informations (position, invited players and groups, welcome messages...). For reference you can find the command used to create the database below:

    CREATE TABLE `warpTable` (`id` INTEGER PRIMARY KEY, `name` varchar(32) NOT NULL DEFAULT 'warp', `creator` varchar(32) NOT NULL DEFAULT 'Player', `world` varchar(32) NOT NULL DEFAULT '0', `x` DOUBLE NOT NULL DEFAULT '0', `y` smallint NOT NULL DEFAULT '0', `z` DOUBLE NOT NULL DEFAULT '0', `yaw` smallint NOT NULL DEFAULT '0', `pitch` smallint NOT NULL DEFAULT '0', `publicAll` boolean NOT NULL DEFAULT '1', `permissions` text NOT NULL, `groupPermissions` text NOT NULL, `welcomeMessage` varchar(100) NOT NULL DEFAULT '', `visits` int DEFAULT '0');

## MySQL
If you want to use MySQL you need to enable it in the `mysql` section in config-file and provide all informations needed to connect to the database-server, including host, port and user:

    mysql:
      enabled: false
      host: 'localhost'
      port: 3306
      database: 'minecraft'
      table: 'warpTable'
      username: 'root'
      password: 'password'

* `enabled` controls if you want to use MySQL,
* `host` the host the MySQL-Server is running on,
* `port` the port that is used by the server,
* `database` the database that should contain the table,
* `table` the name of the table that is used to store the warps. MyWarp will create it if it does not exist,
* `username` the MySQL user that is used to access the server,
* `password` the password of the user entered above.

**Attention:** Even if it says `root` in the default configuration, you should always use a user that only has as many rights as needed!

Once you have entered all informations, just (re)start your server. MyWarp will try to connect with the database using the provided informations. If it cannot connect (mostly because the informations are not correct) you will see an error message in the console and MyWarp will disable itself.

### MySQL database layout
As in SQLite, MyWarp only needs one table that contains all warps with there specific informations (position, invited players and groups, welcome messages...). For reference you can find the command used to create the database below (assuming the table name is `warpTable`):

    CREATE TABLE `warpTable` (`id` INTEGER PRIMARY KEY NOT NULL AUTO_INCREMENT, `name` varchar(32) NOT NULL DEFAULT 'warp', `creator` varchar(32) NOT NULL DEFAULT 'Player', `world` varchar(32) NOT NULL DEFAULT '0', `x` DOUBLE NOT NULL DEFAULT '0', `y` smallint NOT NULL DEFAULT '0', `z` DOUBLE NOT NULL DEFAULT '0', `yaw` smallint NOT NULL DEFAULT '0', `pitch` smallint NOT NULL DEFAULT '0', `publicAll` boolean NOT NULL DEFAULT '1', `permissions` text NOT NULL, `groupPermissions` text NOT NULL, `welcomeMessage` varchar(100) NOT NULL DEFAULT '', `visits` int DEFAULT '0');

## Migrating
If you want to change from SQlite to MySQL or vice-versa and wish to keep existing warps, MyWarp can do the migration for you. Just configure the new database as described above and use the following command:

|Command|Permissions|
|----|----|
|/warp import [-f] [sqlite/mysql]|mywarp.admin.import

The command will connect to the given database (which should be the old one) using the informations provided in the configuration-file and try to import all warps into the new database. Already existing warps will be skipped unless [-f] is used.