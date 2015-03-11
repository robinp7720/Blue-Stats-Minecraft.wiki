All config files are located in the /configs/ directory in the BlueStats root.

All configs are labeled in this manner:

$config[ServerId][Function][Sub Function] = array()

## MySQL

In order for anything to work, you must setup the mysql configs.
there are located in /config/mysql.php
It should look somthing like this:
```
$config[0]["mysql"]["stats"] = array(...
	"host" => "localhost",
	"username" => "minecraft",
	"password" => "password",
	"dbname" => "minecraft",
	"table_prefix" => "Stats_"
);
```
You must configure the details to a user with select privileges for the database