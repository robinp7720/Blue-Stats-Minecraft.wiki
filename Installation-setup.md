# Requirements
+ PHP version higher then 5.2
+ myqlnd





#Installation
Follow the following instructions to get Bluestats Web GUI setup on your webserver.

1)  Download BlueStats Web GUI from 
 [here](https://github.com/robinp7720/Blue-Stats-Minecraft/archive/master.zip) to get the latest dev build, or
 [here](https://github.com/robinp7720/Blue-Stats-Minecraft/releases/latest) to get the latest official release.

2)  Upload the BlueStats files to your web-server. 

3)  Navigate to the **/install** folder where you installed the files in your browser. EG: **yourdomain.com/stats/install**

4)  You will be presented with a step by step guide for installing and setting up BlueStats.

5)  Once you have finished the setup, if for whatever reason they need to be changed, the details can be found in the **config.json** file.

6)  BlueStats 3 comes with lolmewnStats and mcmmo plugins included meaning it will work almost out of the box. All YOU have to do is enable them. To enabled them go to the **/admin** directory, log in and go to the BlueStats plugin tab. There you will see an option for "plugins". There set the value to a json array which includes the plugin name. For example, to enable both plugins, put **["lolmewnStats","mcmmo"]**.

After you have done that, open the BlueStats root directory in your browser, eg "stats.yourdomain.com". This will create the plugin mysql configs. Go to the plugin settings tab in **/admin** and set the mysql configs for the stats databases. 
7)  That's it! It should start working, but if not, click here to go to the troubleshooting page.



