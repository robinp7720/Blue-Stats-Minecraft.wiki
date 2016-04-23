#Oh no! Its all borked and I have no idea why!

1) DONT WORRY! All your data is fine, probably. If you are having an issue with BlueStats, follow these steps to ensure everything is configured correctly.

+ Check that the plugins have been enabled correctly. Open up the bluestats database, and navigate to the _config table.
Run the following query to manually enable the plugin.
 \`BlueStats_config\` SET \`value\`='["query","themeText","lolmewnStats","mcmmo","nameHistory"]' WHERE \`option\`='plugins' and \`plugin\`='BlueStats'_

+ Ensure the database details are correct. Open up the config.php file and check the data is correct. Using MySQL Workbench (or another alternative such as HeidiSQL), use the details from the config.php file to log into your database. This will ensure your database is accepting connections.

+ Check to ensure MySQLnd is installed. If you have no idea what this is, contact your host. They will be able to tell you if it is or not, and will potentially be able to install it for you if not.

+ If you are having theme issues, open up the BlueStats admin panel and go to the advanced section. There open the BlueStats tab and set the theme to material.

If you are having other issues, open an issue and we shall see what we can do.