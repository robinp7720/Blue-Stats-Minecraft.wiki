# Requirements
+ Atleast PHP version 5.0
+ myqlnd

To install BlueStats go to **/install** there you well be shown with a compatibility check and mysql details.

Enter in the mysql details for where the BlueStats config tables should be created. Those configs are then saved to **config.php**

## Setting up plugins
BlueStats 3 comes with lolmewnStats and mcmmo plugins included. To enabled them go to **/admin**  and go to the BlueStats plugin tab. There you will see a plugins option. There set the value to a json array which includes the plugin name. For example, to enable both plugins, put **["lolmewnStats","mcmmo"]**.

After you have done that, open the BlueStats root directory in your browser, eg "stats.example.com". This will create the plugin mysql configs. Go to the plugin settings tab in **/admin** and set the mysql configs. Remember to keep the " in the values as they are saved as json objects.