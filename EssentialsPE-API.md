``EssentialsPE`` has an incredible amount of features, but the main on what those features work is because of its easy to use API. ``EssentialsPE`` provides a custom API for external developers to make it easy to integrate this awesome plugin with other projects for ``PocketMine-MP``.

> Please visit the **[THIS LINK](https://github.com/LegendOfMCPE/EssentialsPE/wiki/%5BTutorial%5D-How-to-access-EssentialsPE's-API-withPocketMine-MP)** to see how does our developers like to access this API: 

Here you have a cheat sheet of the different sections of the API, each one of them point to different type of uses; from AFK status, to Vanishing players on the server.

|Section|Usage|
|-------|-----|
|[**General**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#general-api)|Some functions that doesn't have a special category, but they're useful anyways|
|[**Sessions**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#sessions-api)|Manage player's session features like ``AFK``, ``God`` or ``Vanish`` modes|
|[**AFK**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#afk-api)|Manage the different features of the ``Aways of The Keyboard`` status|
|[**Back**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#back-api)|Let a player go back to the last position before any teleport|
|[**Economy**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#economy-api)|EssentialsPE's basic economy functions|
|[**Entities**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#entities-api)|EssentialsPE's special management of entities|
|[**God mode**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#god-api)|Makes a player invincible|
|[**Homes**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#homes-api)|Manage custom private locations for a player|
|[**Kits**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#kits-api)|Basic implementation of Kits in EssentialsPE|
|[**Mute**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#mute-api)|Ban anyone from the chat|
|[**Nicks**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#nicks-api)|Manage custom display names for a player|
|PowerTool|Manage custom commands or chat macros assigned to a specific item (per player)|
|[**Player vs Player (``PvP``)**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#pvp-api)|Let (or not) players fight with others|
|Teleport Requests|Manage the different types of teleport requests between two players (or a list of players)|
|[**Unlimited mode**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#unlimited-api)|Allow players to place unlimited blocks|
|[**Vanish mode**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#vanish-api)|Makes a player invisible to others|
|[**Warps**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#warps-api)|Manage custom global locations for the server|

=

### General API

* ``getPlayer($player)`` Let you search for a player by its name or nick.
  + Paramerers: ``Player name (string)`` A string containing the name/nick of the player to search for.
  + Return:
     - ``Boolean`` _False_ if the player isn't found.
     - ``Player Object`` The player that was found.

* ``colorMessage($message, $player = null)`` Replace color codes inside a message with a real colored message.
  + Parameters:
     - ``Message (string)`` The string to color.
     - ``Player name (string) [OPTIONAL]`` The player to test the permission ``essentials.colorchat``.
  + Return:
     - ``Boolean`` If the player (if specified) doesn't has permission to use colored messages.
     - ``String`` The message with real color codes.

* ``isReparable($item)`` Tell if an item can be repaired.
  + Parameters: ``Item Object`` The item to work over.
  + Return: ``Boolean`` _True_ if the item specified is reparable, _False_ if not.

* ``getNearPlayers(Player $player, $radius = null)`` Show the nears player to the target one.
  + Parameters: 
     - ``Player Object`` The player to work over.
     - ``Radius (integer) [OPTIONAL]`` The radius to scan.
  + Return:
     - ``Boolean`` _False_ if the radius specified isn't an _integer_.
     - ``Array`` an array with all the players found... in Objects.

* ``setPlayerTime($player, $time, $static = false)`` Sets the player time. (Dawn, day, noon, night, etc...)
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Time (integer)`` The time to set (in ticks).
     - ``Static (boolean) [OPTIONAL]`` If the time to set will be static or can flow.
  + Return: ``Boolean`` _True_ if the packet was sent correctly, _False_ if one of the arguments isn't valid.

* ``getItem($item_name)`` Gets an item by name, and supports Metadata too!
  + Parameters:
     - ``Item Name (string)`` The item name to look for. You can also add metadata for this parameter, the function separates the Item ID/Name and the Metadata with a ':', for example, if I want to get a _Granite_ block, I should assign the _item name_ parameter has: '_1:1_' or '_stone:1_'
  + Return:
     - ``Item Object``/``Block Item Object`` if the item was found.
     - ``Boolean`` _False_ if the Item was not found.

=

### Sessions API

* ``sessionExists($player)`` Tells if a session exists for a specific player.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Boolean`` _True_ if the Session exists, _False_ if doesn't.

* ``createSession($player)`` Creates a new session for a player using the configuration needed.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Void``.

* ``removeSession($player)`` Removes an existing session of a player.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Void``

=

### AFK API

* ``isAFK($player)`` Tells if a player is _Away From the Keyboard_.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Boolean`` _True_ if it's AFK, _False_ if not.

* ``setAFK($player, $state, $broadcast = true)`` Set the _AFK status_ of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will activate it, _False_ will deactivate it.
     - ``Broadcast (boolean) [OPTIONAL]`` Allow to broadcast (or not) the  status change.
  + Return: ``Boolean`` _True_ if successfully set AFK to the player, _False_ if not.

* ``switchAFKMode($player, $broadcast = true)`` Automatically switch the _AFK status_. Activate it if isn't activated and vice versa.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Broadcast (boolean) [OPTIONAL]`` Allow to broadcast (or not) the  status change.
  + Return: ``Void``.

=

### Back API

* ``getLastPlayerPosition($player)`` Get the last player position. (Doesn't include Rotation)
  + Parameters: ``Player Object`` The player to work over.

* ``getLastPlayerRotation($player)`` Get the last player rotation. (Obviously doesn't include Position :stuck_out_tongue_winking_eye:)
  + Parameters: ``Player Object`` The player to work over.

* ``setLastPlayerPosition($player, $pos, $yaw, $pitch)`` Saves the last position and rotation of a player before teleporting.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Position Object`` The position to save.
     - ``Yaw (integer)`` The X-axis rotation to save.
     - ``Pitch (integer)`` The Y-axis rotation to save.

* ``removePlayerLastPosition($player)`` Removes the last know position of a player.
  + Parameters: ``Player Object`` The player to work over.

* ``returnPlayerToLastKnownPosition($player)`` Teleports the player back to the last known spot.
  + Parameters: ``Player Object`` The player to work over.

=

### Economy API

* ``getDefaultBalance()`` Gets the default balance for new players.
  + Parameters: _Null_.
  + Return: ``Balance (integer)`` The default balance specified in the config file.

* ``getMaxBalance()`` Gets the max balance that a player can own.
  + Parameters: _Null_.
  + Return: ``Balance (integer)`` The max balance specified in the config file.

* ``getMinBalance()`` Gets the minimum balance that a player can own.
  + Parameters: _Null_.
  + Return: ``Balance (integer)`` The minium balance specified in the config file.

* ``getCurrencySymbol()`` Return the currency symbol used for balances.
  + Parameters: _Null_.
  + Return: ``Symbol (string)`` The symbol to use for currency.

* ``getPlayerBalance($player)`` Get the current balance of a player.
  + Parameters: ``Player $player`` The player to work over.
  + Return: ``Balance (integer)`` The player current balance.

* ``setPlayerBalance($player, $balance)`` Modify a player's balance.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Balance (integer)`` The new balance to set.
  + Return: ``Void``.

* ``addToPlayerBalance($player, $balance)`` Add a quantity to a player's balance (Support negative values too!)
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Balance (integer)`` The balance to add to player's actual balance; if you want to subtract, just specify a negative value :wink: .
  + Return ``Void``.

* ``getItemWorth($itemId)`` Get the worth of an item.
  + Parameters: ``ItemId (integer)`` The Item ID to work over.
  + Return:
     - ``Boolean`` _False_ if the worth is not available.
     - ``Worth (integer)`` The item worth if found.

* ``setItemWorth($itemId, $worth)`` Modify an Item's worth.
  + Parameters:
     - ``ItemId (integer)`` The Item ID to work over.
     - ``Worth (integer)`` The worth to set.
  + Return ``Void``.

* ``sellPlayerItem($player, $item, $amount = null)`` Takes an item from a player's inventory, sell it and add the corresponding worth to the player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Item Object`` The item to take.
     - ``Amount [OPTIONAL]`` The amount of items to take.
  + Return:
     - ``Boolean`` _False_ If the player doesn't have the item, or the amount specified.
     - ``Worth (integer)`` The worth obtained from the item.
     - ``Array (Amount [integer], Worth [integer])`` The amount of items sold and the worth obtained.

=

### Entities API

* ``nuke($player)`` Spawn a carpet of bomb around the specified player.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Void``.

* ``antioch($player)`` Spawn a live TNT at the spot that the specified player is looking at.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Void``.

* ``createTNT($pos)`` Spawn live TNT at the position specified.
  + Parameters: ``Position Object`` The position ot work over.
  + Return: ``Void``.

=

### God API

* ``isGod($player)`` Tell if a player has its _God mode_ active
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Boolean`` _True_ if the player is in _God mode_, _False_ if not.

* ``setGodMode($player, $state)`` Set the _God mode_ of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The mode to set: _True_ will activate it, _False_ will deactivate it.
  + Return: ``Boolean`` _True_ if the mode was successfully updated, _False_ if not.

* ``switchGodMode($player)`` Automatically switch the _God mode_. Activate it if isn't activated and vice versa.
  + Parameters: ``Player Object`` The player to work over.
  + Return: `Void``.

=

### Homes API

* ``homeExists($player, $home)`` Tell if a player has a home with that name.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Home (string)`` The home name to check.
  + Return: ``Boolean`` _True_ if the player has a home with that name, _False_ if not.

* ``getHome($player, $home)`` Get a home's information.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Home (string)`` The home to check.
  + Return:
     - ``Boolean`` _False_ if the home doesn't exists or if the home level doesn't exists.
     - ``Array (Position Object, Yaw [integer], Pitch [integer])`` The home information.

* ``setHome($player, $home, $pos, $yaw = 0, $pitch = 0)`` Creates a new home or updates an existing one with the specified information.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Home (string)`` The home name.
     - ``Position Object`` The XYZ coordinates and Level for the home.
     - ``Yaw (integer) [OPTIONAL]`` The X-Axis direction to set.
     - ``Pitch (integer) [OPTIONAL]`` The Y-Axis direction to set.

* ``removeHome($player, $home)`` Removes a home.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Home (string)`` The home to remove.
  + Return: ``Boolean`` _True_ if the home successfully was removed, _False_ if the home doesn't exists or wan't removed.

* ``homeList($player, $inArray = false)`` Get a list of homes that a player has.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``InArray (boolean)`` Specify if you want the list as an _Array_ or a _String_.
  + Return:
     - ``Home List (array)`` An array with the homes list.
     - ``Home List (string)`` A string with the homes list.

=

### Kits API

* ``kitExists($kit)`` Tell if a kit exists.
  + Parameters: ``Kit (string)`` The kit to check.
  + Return: ``Boolean`` _True_ if the kit exists, _False_ if not.

* ``getKit($kit)`` Get kit's item list.
  + Parameters: ``Kit (string)`` The kit to get.
  + Return:
     - ``Boolean`` _False_ if the it doesn't exists.
     - ``Item List (array)`` The list of items.

* ``kitList($inArray = false)`` Get a list of all the available kits.
  + Parameters: ``InArray (boolean)`` Specify if you want to get the list as an _Array_ or a _String_.
  + Return:
     - ``Kit List (array)`` An array with the kit list.
     - ``Kit List (string)`` A string with the kit list.

=

### Mute API

* ``isMuted($player)`` Tell if a player is _Muted_ or not.
  + Parameters: ``Player Object`` The player to work over.

* ``setMuted($player $state)`` Set the _Mute_ state of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will mute the player, _False_ will unmute.

* ``switchMute($player)`` Automatically switch the _Mute_ state of a player. Activate it if isn't activated and vice versa.
  + Parameters: ``Player Object`` The player to work over.

=

### Nicks API

* ``setNick($player, $nick, $save = true)`` Set's the DisplayName (aka _Nick_) for a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Nick (string)`` The nick to set.
     - ``Save (boolean) [OPTIONAL]`` Saves the nick, or not.
  + Return: ``Boolean`` _True_ if the nick was successfully changed, _False_ if not.

* ``removeNick($Player, $save = true)`` Removes the DisplayeName (aka _Nick_) of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``Save (boolean) [OPTIONAL]`` Saves the new nick (in this case, it's removed).
  + Return: ``Boolean`` _True_ if the nick was successfully removed, _False_ if not.

* ``getNick($player)`` Get the nick of a player.
  + Parameters: ``Player Object`` The player to work over.
  + Return: ``Nick/Name (string)`` The player nick (if available, if not, it will return the player name).

=

### PvP API

* ``isPvPEnabled($player)`` Tell if a player has PvP enabled.
  + Parameters: ``Player Object`` The player to work over.

* ``setPvP($player, $state)`` Set the _PvP_ state of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will enable PvP, _False_ will disable it.

* ``switchPvP($player)`` Automatically switch the _Mute_ state of a player. Activate it if isn't activated and vice versa.
  + Parameters: ``Player Object`` The player to work over.

=

### Unlimited API

* ``isUnlimitedEnabled($player)`` Tell if the _Unlimited placing of Blocks_ is enabled.
  + Parameters: ``Player Object`` The player to work over.

* ``setUnlimited($player, $state)`` Set the state of the _Unlimited mode_.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will enable it, _False_ will disable it.

* ``switchUnlimited($player)`` Automatically switch the _Unlimited mode_. Activate it if isn't activated and vice versa.
  Parameters: ``Player Object`` The player to work over.

=

### Vanish API

* ``isVanished($player)`` Tell if a player is vanished.
  + Parameters: ``Player Object`` The player to work over.

* ``setVanish($player, $state)`` Vanish or unvanish a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will vanish the player, _False_ will unvanish.

=

### Warps API

* ``warpExists($warp)`` Tell if a warp exists.
  + Parameters: ``Warp (string)`` The warp to search for.
  + Return: ``Boolean`` _True_ if the warp exists, _False_ if not.

* ``getWarp($warp)`` Get a warp information, if exists.
  + Parameters: ``Warp (string)`` The warp to search for.
  + Return:
     - ``Boolean``: _False_ if the warp does't exists.
     - ``Array (Position Object, Yaw [integer], Pitch [integer])`` The warp information.

* ``setWarp($warp, $pos, $yaw = 0, $pitch = 0)`` Creates or updates a warp.
  + Parameters:
     - ``Warp (string)`` The warp to create or update.
     - ``Position Object`` The desired position for the warp.
     - ``Yaw (integer) [OPTIONAL]`` The X-Axis direction to set.
     - ``Pitch (integer) [OPTIONAL]`` The Y-Axis direction to set.
  + Return: ``Boolean`` _True_ if the warp was successfully created or updated, _False_ if not.

* ``removeWarp($warp)`` Removes a warp from the server.
  + Parameters: ``Warp (string)`` The warp to remove.
  + Return: ``Boolean`` _True_ if the warp was successfully removed, _False_ if not or the warp doesn't exists.

* ``warpList($inArray = false)`` Get a list of all the available warps in the server.
  + Parameters: ``InArray (boolean) [OPTIONAL]`` Specify if yo want to get the list as an array or a string.
  + Return:
     - ``Warp List (array)`` An array with the warp list.
     - ``Warp List (string)`` A string with the warp list.