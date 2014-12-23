PocketMine-MP allow plugin developers to make their own API inside a plugin format and let other developers access that API, it seems tricky but its pretty easy to use once you know how to.

Let's use a simple example and go Step by Step.

=
###### NOTE: 
You should add the ``softdepent`` property inside the ``Plugin.yml`` file of your plugin, so Pocketmine will be able to see that your plugin can use EssentialsPE:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Add_To_SoftDepend.PNG)

Also you will need to import EssentialsPE's PHAR file (or just the ``Loader.php``) into your IDE's external libraries to make it easier to work with.

=

1. Create a new function on your Main PHP class, called ``getEssentialsPEAPI()``:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Create_getEssentialsPEAPI()_function.PNG)

2. Verify that it is working:
  - Using Pocketmine's ``isPluginEnabled()`` function let's see if EssentialsPE is loaded, enabled and ready to use:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Verify_that_EssentialsPE_is_Loaded.PNG)

3. Return values:
  - Now lets return some values. ``If`` the plugin is loaded, return EssentialsPE's API using Pocketmine's ``getPlugin`` function; else it will return ``false``:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Return_Values.PNG)

4. Specify the correct function parameters and values:
  - This comments will allow our plugin to understand what values are returned and how to interpret them:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Specify_Returning_Values.PNG)

5. Enjoy!:
  - Now you can use the ``getEssentialsPEAPI()`` functions to use EssentialsPE's API with your plugin:

![](https://github.com/LegendOfMCPE/Images-xD/blob/master/EssentialsPE/Play_With_EssentialsPE_API.PNG)