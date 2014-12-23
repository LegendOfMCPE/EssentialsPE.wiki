PocketMine-MP allow plugin developers to make their own API inside a plugin format and let other developers access that API, it seems tricky but its pretty easy to use once you know how to.

Let's use a simple example and go Step by Step.

=
###### NOTE: 
You should add the ``softdepent`` property inside the ``Plugin.yml`` file of your plugin, so Pocketmine will be able to see that your plugin can use EssentialsPE:

Also you will need to import EssentialsPE's PHAR file (or just the ``Loader.php``) into your IDE's external libraries to make it easier to work with.

=

1. Create a new function on your Main PHP class, called ``getEssentialsPEAPI()``:

2. Verify that it is working:
  - Using Pocketmine's ``isPluginEnabled()`` function let's see if EssentialsPE is loaded, enabled and ready to use:

3. Return values:
  - Now lets return some values. ``If`` the plugin is loaded, return EssentialsPE's API using Pocketmine's ``getPlugin`` function; else it will return ``false``:

4. Specify the correct function parameters and values:
  - This comments will allow our plugin to understand what values are returned and how to interpret them:

5. Enjoy!:
  - Now you can use the ``getEssentialsPEAPI()`` functions to use EssentialsPE's API with your plugin: