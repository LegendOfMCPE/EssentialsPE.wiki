Now, PocketMine-MP 1.4 lets us manage plugin features using **Permission Nodes**, and ``EssentialsPE`` has special permission nodes for each function.

Here us a list of permission nodes, and how to use them!

=

#### General

``essentials.ban.exempt``: Prevent the player from being banned, or unban him while joining the server.

``essentials.colorchat``: Allow the usage of color codes inside messages or while running commands.

=

#### AFK mode

``essentials.afk``: Allow the player to toggle the _Away From the Keyboard_ status.

``essentials.afk.other``: Allow to set the _AFK_ mode on another player.

``essentials.afk.kickexempt``: Prevent the player from being kicked for **AFKing**. 

``essentials.afk.preventauto``: Removes AutoAFK.

=

#### Antioch

``essentials.antioch``: Place live TNT at the spot you're looking at.

=

#### Back

``essentials.back``: Allow the player to return to their last spot before teleporting.

``essentials.back.ondeath``: Allow the player to return the place where it death.

=

#### Break

``essentials.break``: Allow player to break the block you're looking at.

``essentials.break.bedrock``: Allow player to break _Bedrock_ blocks.

=

#### Broadcast

``essentials.broadcast``: Allow player to broadcast a message to all the server with the tag **[Broadcast]**

=

#### Burn
``essentials.burn``: Sets a player on fire!

=

#### Clear Inventory

``essentials.clearinventory``: Clear the whole of your inventory.

``essentials.clearinventory.other``: Clear other people's inventory.

=

#### Compass

``essentials.compass``: Allow player to see your bearing direction.

=

#### Depth

``essentials.depth``: Get your current height related to the sea-level.

=

#### Essentials

``essentials.essentials``: See the current version of EssentialsPE.

``essentials.essentials.reload``: Reload EssentialsPE's _config file_.

***Coming Soon!)*** ``essentials.essentials.update``: Allow admin to update EssentialsPE to its latest version, if available.

=

#### Extinguish

``essentials.extinguish``: Extinguish a player that is set on fire.

``essentials.extinguish.other``: Extinguish another player.

=

#### Fly

``essentials.fly``: Allows you to fly in Survival or Adventure mode.

=

#### GetPos

``essentials.getpos``: Let you see your current position in the world.

``essentials.getpos.other``: See the position of another player an the world it is on.

=

#### Gamemode

``essentials.gamemode``: Allows you to change gamemodes with ease.

=

#### God mode

``essentials.god``: Let you toggle the _God mode_.

``essentials.god.other``: Toggle the _God mode_ of another player.

``essentials.god.pvp``: Allow a _God player_ to attack other players.

=

#### Heal

``essentials.heal``: Heal yourself!

``essentials.heal.other``: Heal another player.

=

#### Homes

``essentials.delhome``: Removes an existing home.

``essentials.home``: Teleport to an existing home.

``essentials.sethome``: Creates or updates the position of a home.

=

#### Item

``essentials.item``: Gives yourself an item.

``essentials.itemspawn``: Let you spawn any item using the _/item_ command.

``essentials.itemspawn.item-all``: Let you spawn any item.

``essentials.itemspawn.[item ID]``: Let you spawn the item of the corresponding ID.

=

#### ItemDB

``essentials.itemdb``: Let you see the information attached to the current holding item.

=

#### Jump

``essentials.jump``: Teleport to the spot you're looking at.

=

#### KickAll

``essentials.kickall``: Ability to kick everybody from the server (Except the issuer) using the command _/kickall_.

=

#### Kill

``essentials.kill``: Kill other people using the command _/kill_.

``essentials.suicide``: Suicide using the _/suicide_ command.

=

#### More

``essentials.more``: Get a stack of the item you hold.

``essentials.oversizedstacks``: Ability to get oversized stacks of items.

=

#### Mute

``essentials.mute``: Allow a player to mute other people.

``essentials.mute.exempt``: Prevent the player from being muted.

=

#### Near

``essentials.near``: Let you see who is near.

``essentials.near.other``: See who is near to another player.

=

#### Nicks

``essentials.nick``: Change your in-game nickname!

``essentials.nick.other``: Change others' nicknames.

=

#### Nuke

``essentials.nuke``: Spawn a carpet bomb above you.

``essentials.nuke.other``: Spawn a carpet bomb above another player.

=

#### PowerTool

``essentials.powertool``: Assign commands and chat macros to an item, or disable them.

``essentials.powertool.append``: Let you add multiple commands to an item.

``essentials.powertooltoggle``: Clean the item of commands and chat macros.

=

### Player Time (``PTime``) 

``essentials.ptime``: Change your current time in the world.
 
``essentials.ptime.other``: Change the time of another player. 

=

#### Player vs Player (``PvP``)

``essentials.pvp``: Toggle the ability to fight with other people.

=

#### RealName

``essentials.realname``: See the real name of a player.

=

#### Repair

``essentials.repair``: Repair the item you're holding.

``essentials.repair.all``: Repair all the items in your inventory.

``essentials.repair.armor``: Even repair the armor you wear!

=

#### Seen

``essentials.seen``: Check the last time a player was online.

=

#### Signs

``essentials.sign``: Manage EssentialsPE's _Special Signs_.

``essentials.sign.color``: Add color to your signs!

* Break:

  ``essentials.sign.break``: Remove any special sign.

  ``essentials.sign.break.free``: Remove a _[Free]_ sign.

  ``essentials.sign.break.gamemode``: Remove a _[Gamemode]_ sign.

  ``essentials.sign.break.heal``: Remove a _[Heal]_ sign.

  ``essentials.sign.break.repair``: Remove a _[Repair]_ sign.

  ``essentials.sign.break.time``: Remove a _[Time]_ sign.

  ``essentials.sign.break.teleport``: Remove a _[Teleport]_ sign.

  ``essentials.sign.break.warp``: Remove a _[Warp]_ sign.

* Create:

  ``essentials.sign.create``: Create any _Special Sign_.

  ``essentials.sign.create.free``: Create a _[Free]_ sign.

  ``essentials.sign.create.gamemode``: Create a _[Gamemode]_ sign.

  ``essentials.sign.create.heal``: Create a _[Heal]_ sign.

  ``essentials.sign.create.repair``: Create a _[Repair]_ sign.

  ``essentials.sign.create.time``: Create a _[Time]_ sign.

  ``essentials.sign.create.teleport``: Create a _[Teleport]_ sign.

  ``essentials.sign.create.warp``: Create a _[Warp]_ sign.

* Use

  ``essentials.sign.use``: Use any _Special Sign_.

  ``essentials.sign.use.free``: Use a _[Free]_ sign.

  ``essentials.sign.use.gamemode``: Use a _[Gamemode]_ sign.

  ``essentials.sign.use.heal``: Use a _[Heal]_ sign.

  ``essentials.sign.use.repair``: Use a _[Repair]_ sign.

  ``essentials.sign.use.time``: Use a _[Time]_ sign.

  ``essentials.sign.use.teleport``: Use a _[Teleport]_ sign.

  ``essentials.sign.use.warp``: Use a _[Warp]_ sign.

=

#### Spawn

``essentials.setspawn``: Change the server main spawn point.

``essentials.spawn``: Teleport back to the server main spawn point.

=

#### Sudo

``essentials.sudo``: Execute a command as another player.

``essentials.sudo.exempt``: Prevents a player from being sudo'ed.

=

#### Teleport

``essentials.tpall``: Teleport everybody to you.

``essentials.tphere``: Teleport another player to you.

* Requests

  ``essentials.tpa``: Makes a teleport request. _(Teleport to another player)_

  ``essentials.tpahere``: Makes a teleport request. _(Teleport another player to you)_

  ``essentials.tpaccept``: Accept a teleport request.

  ``essentials.tpdeny``: Deny a teleport request.

=

#### TempBan

``essentials.tempban``: Temporarily bans a player.

=

#### Top

``essentials.top``: Teleport to the highest spot at your position.

=

#### Trees

***(Coming Soon!)*** ``essentials.bigtree``: Ability to place a big tree where you're looking at.

***(Coming Soon!)*** ``essentials.tree``: Ability to place a _normal_ tree where you're looking at.

=

#### Unlimited mode

``essentials.unlimited``: Enable the _Unlimited placing of Blocks_ mode.

``essentials.unlimited.other``: Enable the _Unlimited mode_ for other players.

=

#### Vanish mode

``essentials.vanish``: Hide yourself from other players!

``essentials.vanish.other``: Hide another player.

``essentials.vanish.pvp``: Allow vanished players to attack other players.

=

#### Warps

``essentials.delwarp``: Removes a warp.

``essentials.setwarp``: Create or update the position of a warp.

``essentials.warp``: Access to the _/warp_ command.

``essentials.warps.*``: Access to any warp.

``essentials.warps.[warp name]``: Access to the specified warp.

=

#### World

``essentials.world``: Teleport to another world, if it exists.