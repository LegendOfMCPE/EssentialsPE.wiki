``EssentialsPE`` has an incredible amount of features, but the main on what those features work is because of its easy to use API. ``EssentialsPE`` provides a custom API for external developers to make it easy to integrate this awesome plugin with other projects for ``PocketMine-MP``.

> Please visit the **[THIS LINK](https://github.com/LegendOfMCPE/EssentialsPE/wiki/%5BTutorial%5D-How-to-access-EssentialsPE's-API-withPocketMine-MP)** to see how does our developers like to access this API: 

Here you have a cheat sheet of the different sections of the API, each one of them point to different type of uses; from AFK status, to Vanishing players on the server.

|Section|Usage|
|-------|-----|
|[**General**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#general-api)|Some functions that doesn't have a special category, but they're useful anyways|
|[**Sessions**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#sessions-api)|Manage player's session features like ``AFK``, ``God`` or ``Vanish`` modes|
|[**AFK**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#afk-api)|Manage the different features of the ``Aways of The Keyboard`` status|
|[**Back**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#back-api)|Let a player go back to the last position before any teleport|
|[**Entities**](https://github.com/LegendOfMCPE/EssentialsPE/wiki/EssentialsPE-API#entities-api)|EssentialsPE's special management of entities|
|God mode|Makes a player invincible|
|Homes|Manage custom private locations for a player|
|Mute|Ban anyone from the chat|
|Nicks|Manage custom display names for a player|
|PowerTool|Manage custom commands or chat macros assigned to a specific item (per player)|
|Player vs Player (``PvP``)|Let (or not) players fight with others|
|Teleport Requests|Manage the different types of teleport requests between two players (or a list of players)|
|Unlimited mode|Allow players to place unlimited blocks|
|Vanish mode|Makes a player invisible to others|
|Warps|Manage custom global locations for the server|

=

### General API

* ``getPlayer($player)`` Let you search for a player by its name or nick.
  + Paramerers: ``Player name (string)`` A string containing the name/nick of the player to search for.

* ``colorMessage($message, $player = null)`` Replace color codes inside a message with a real colored message.
  + Parameters:
     - ``Message (string)`` The string to color.
     - ``Player name (string) [OPTIONAL]`` The player to test the permission ``essentials.colorchat``.

* ``isReparable($item)`` Tell if an item can be repaired.
  + Parameters: ``Item Object`` The item to work over.

* ``getNearPlayers(Player $player, $radius = null)`` Show the nears player to the target one.
  + Parameters: 
     - ``Player Object`` The player to work over.
     - ``Radius (integer) [OPTIONAL]`` The radius to scan.

=

### Sessions API

* ``sessionExists($player)`` Tells if a session exists for a specific player.
  + Parameters: ``Player Object`` The player to work over.

* ``createSession($player)`` Creates a new session for a player using the configuration needed.
  + Parameters: ``Player Object`` The player to work over.

* ``removeSession($player)`` Removes an existing session of a player.
  + Parameters: ``Player Object`` The player to work over.

=

### AFK API

* ``isAFK($player)`` Tells if a player is _Away From the Keyboard_.
  + Parameters: ``Player Object`` The player to work over.

* ``setAFK($player, $state)`` Set the AFK status of a player.
  + Parameters:
     - ``Player Object`` The player to work over.
     - ``State (boolean)`` The state to set: _True_ will activate the AFK mode, _False_ will deactivate it.

* ``switchAFKMode($player)`` Automatically switch the AFK mode, activate it if isn't activated and vice versa.
  + Parameters: ``Player Object`` The player to work over.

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

### Entities API

* ``nuke($player)`` Spawn a carpet of bomb around the specified player.
  + Parameters: ``Player Object`` The player to work over.

* ``antioch($player)`` Spawn a live TNT at the spot that the specified player is looking at.
  + Parameters: ``Player Object`` The player to work over.

* ``createTNT($pos)`` Spawn live TNT at the position specified.
  + Parameters: ``Position Object`` The position ot work over.