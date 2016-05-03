Since EssentialsPE contains much features, we need to have a way to restrict the access of certain features 
    to specific players (Guests, Moderators or Administrators).

You can configure the following permission nodes with any `Permission Manager Plugin`

=

* `essentials.ban`:
  * Default: false
  * Description: Ban utilities nodes
  * Children Nodes:
    * `essentials.ban.exempt`:
      * Default: op
      * Description: Prevent the player from being banned
* `essentials.colorchat`:
  * Default: op
  * Description: Allow to chat using colors!
* `essentials.afk`:
  * Default: false
  * Description: Toggle the AFK status
  * Children Nodes:
    * `essentials.afk.use`:
      * Default: true
      * Description: Change self AFK status
    * `essentials.afk.other`:
      * Default: op
      * Description: Change other's AFK status
    * `essentials.afk.preventauto`:
      * Default: op
      * Description: Players with this permission will NOT be put into AFK after a period of inaction
    * `essentials.afk.kickexempt`:
      * Default: op
      * Description: Exempt the user from being auto kicked for AFK
* `essentials.antioch`:
  * Default: op
  * Description: Place live TNT at the spot you're looking at
* `essentials.back`:
  * Default: false
  * Description: Return to your previous spot before teleporting
  * Children Nodes:
    * `essentials.back.use`:
      * Default: op
      * Description: Return to your previous spot before teleporting
    * `essentials.back.ondeath`:
      * Default: op
      * Description: Return to the place where you die
* `essentials.balance`:
  * Default: false
  * Description: Allow players to see their balance
  * Children Nodes:
    * `essentials.balance.use`:
      * Default: true
      * Description: See your current balance
    * `essentials.balance.other`:
      * Default: op
      * Description: Let players to see other's balance
* `essentials.bigtree`:
  * Default: op
  * Description: Spawns a big tree
* `essentials.break`:
  * Default: false
  * Description: Breaks the block you're looking at
  * Children Nodes:
    * `essentials.break.use`:
      * Default: op
      * Description: Breaks the block you're looking at
    * `essentials.break.bedrock`:
      * Default: op
      * Description: Allow to break Bedrock
* `essentials.broadcast`:
  * Default: op
  * Description: Broadcast a message
* `essentials.burn`:
  * Default: op
  * Description: Set a player on fire
* `essentials.clearinventory`:
  * Default: false
  * Description: Clear a player inventory
  * Children Nodes:
    * `essentials.clearinventory.use`:
      * Default: op
      * Description: Clear self inventory
    * `essentials.clearinventory.other`:
      * Default: op
      * Description: Clear other's inventory
* `essentials.compass`:
  * Default: true
  * Description: Display your current bearing direction
* `essentials.condense`:
  * Default: true
  * Description: Compact items into blocks in your inventory!
* `essentials.delhome`:
  * Default: true
  * Description: Remove one of your homes
* `essentials.delwarp`:
  * Default: op
  * Description: Remove a warp
* `essentials.depth`:
  * Default: true
  * Description: Get your current height related to sea-level
* `essentials.eco`:
  * Default: false
  * Description: Access to the /eco command
  * Children Nodes:
    * `essentials.eco.use`:
      * Default: op
      * Description: Access the /eco command
    * `essentials.eco.loan`:
      * Default: true
      * Description: Allow players to have negative balance
* `essentials.essentials`:
  * Default: op
  * Description: See the current Essentials version
* `essentials.extinguish`:
  * Default: false
  * Description: Extinguish a player
  * Children Nodes:
    * `essentials.extinguish.use`:
      * Default: op
      * Description: Extinguish yourself
    * `essentials.extinguish.other`:
      * Default: op
      * Description: Extinguish other players
* `essentials.fly`:
  * Default: false
  * Description: Fly in Survival or Adventure mode!
  * Children Nodes:
    * `essentials.fly.use`:
      * Default: op
      * Description: Switch your own fly mode
    * `essentials.fly.others`:
      * Default: op
      * Description: Make other players fly!
* `essentials.gamemode`:
  * Default: op
  * Description: Change your gamemode!
* `essentials.geoip`:
  * Default: false
  * Description: GeoLocation nodes
  * Children Nodes:
    * `essentials.geoip.show`:
      * Default: op
      * Description: See other's location in the real world
    * `essentials.geoip.hide`:
      * Default: false
      * Description: Hide location from other users that 'have' permissions to see it
* `essentials.getpos`:
  * Default: false
  * Description: Get any player's position
  * Children Nodes:
    * `essentials.getpos.use`:
      * Default: op
      * Description: Get your position
    * `essentials.getpos.other`:
      * Default: op
      * Description: Get other player's position
* `essentials.god`:
  * Default: false
  * Description: Prevent a player to take any damage
  * Children Nodes:
    * `essentials.god.use`:
      * Default: op
      * Description: Prevent you to take damage
    * `essentials.god.other`:
      * Default: op
      * Description: Prevent other players to take damage
    * `essentials.god.pvp`:
      * Default: op
      * Description: Let you attack other players while you're in god mode
* `essentials.hat`:
  * Default: op
  * Description: Get some new cool headgear!
* `essentials.heal`:
  * Default: false
  * Description: Heal yourself or other players
  * Children Nodes:
    * `essentials.heal.use`:
      * Default: op
      * Description: Heal yourself
    * `essentials.heal.other`:
      * Default: op
      * Description: Heal other players
* `essentials.home`:
  * Default: false
  * Description: Get to your home!
  * Children Nodes:
    * `essentials.home.use`:
      * Default: true
      * Description: List or teleport to your homes
    * `essentials.home.bed`:
      * Default: true
      * Description: Set a home where you last sleep
* `essentials.item`:
  * Default: op
  * Description: Gives yourself an item
* `essentials.itemdb`:
  * Default: op
  * Description: Let you see information attached to an item
* `essentials.itemspawn`:
  * Default: op
  * Description: Let you spawn any item using /item
  * Children Nodes:
    * `essentials.itemspawn.item-all`:
      * Default: op
      * Description: Let you spawn any item
* `essentials.jump`:
  * Default: op
  * Description: Teleport you to the block you're looking at
* `essentials.kickall`:
  * Default: op
  * Description: Kick all the online players except the sender
* `essentials.kill`:
  * Default: false
  * Description: Kill a player!
  * Children Nodes:
    * `essentials.kill.use`:
      * Default: op
      * Description: Commit to suicide
    * `essentials.kill.other`:
      * Default: op
      * Description: Kill other players
* `essentials.kit`:
  * Default: false
  * Description: Access to the /kit command
  * Children Nodes:
    * `essentials.kit.use`:
      * Default: true
      * Description: Access to the /kit command
    * `essentials.kit.other`:
      * Default: op
      * Description: Give a kit to other players
* `essentials.lightning`:
  * Default: op
  * Description: Strike a lightning!
* `essentials.more`:
  * Default: op
  * Description: Get a stack of the item you're holding
* `essentials.msg`:
  * Default: true
  * Description: Send private messages to other players
* `essentials.mute`:
  * Default: false
  * Description: Mute a player from the chat
  * Children Nodes:
    * `essentials.mute.use`:
      * Default: op
      * Description: Mute a player from the chat
    * `essentials.mute.exempt`:
      * Default: op
      * Description: Prevent a player from being muted
    * `essentials.mute.notify`:
      * Default: true
      * Description: Tell a user until when is muted from the chat
* `essentials.near`:
  * Default: false
  * Description: Let you search for near players
  * Children Nodes:
    * `essentials.near.use`:
      * Default: op
      * Description: Display players near to you
    * `essentials.near.other`:
      * Default: op
      * Description: Let you see who is near to another player
* `essentials.nick`:
  * Default: false
  * Description: Change your or others name
  * Children Nodes:
    * `essentials.nick.use`:
      * Default: op
      * Description: Change self nickname
    * `essentials.nick.other`:
      * Default: op
      * Description: Change others name
* `essentials.nuke`:
  * Default: false
  * Description: Spawn a thin carpet of bomb
  * Children Nodes:
    * `essentials.nuke.use`:
      * Default: op
      * Description: Spawn a thin carpet of bomb
    * `essentials.nuke.other`:
      * Default: op
      * Description: Allow to spawn a nuke on other player's position
* `essentials.oversizedstacks`:
  * Default: op
  * Description: Allow to get oversized stacks
* `essentials.pay`:
  * Default: true
  * Description: Pay another player from your balance
* `essentials.powertool`:
  * Default: false
  * Description: Allow to toggle and use PowerTool
  * Children Nodes:
    * `essentials.powertool.use`:
      * Default: op
      * Description: Access the /powertool command
    * `essentials.powertool.append`:
      * Default: op
      * Description: Let you add multiple commands to the PowerTool
* `essentials.powertooltoggle`:
  * Default: op
  * Description: Allow to disable PowerTool from all the items (of a player)
* `essentials.ptime`:
  * Default: false
  * Description: Change your current time!
  * Children Nodes:
    * `essentials.ptime.use`:
      * Default: op
      * Description: Change your own time
    * `essentials.ptime.other`:
      * Default: op
      * Description: Change other's time
* `essentials.pvp`:
  * Default: op
  * Description: Toggle PvP on/off
* `essentials.realname`:
  * Default: op
  * Description: See a player's realname
* `essentials.repair`:
  * Default: false
  * Description: Repair the item you're holding
  * Children Nodes:
    * `essentials.repair.use`:
      * Default: op
      * Description: Access the /repair command
    * `essentials.repair.all`:
      * Default: op
      * Description: Let you repair all the damaged tools/armors on your inventory
    * `essentials.repair.armor`:
      * Default: op
      * Description: Let your repair the equipped armor while using /repair all
* `essentials.reply`:
  * Default: true
  * Description: Allow the player to quick reply to the last player that messaged him
* `essentials.seen`:
  * Default: op
  * Description: Check player's last online time
* `essentials.sell`:
  * Default: true
  * Description: Sell an item with the /sell command
* `essentials.sethome`:
  * Default: true
  * Description: Create/update a home
* `essentials.setspawn`:
  * Default: op
  * Description: Change your server's general spawn
* `essentials.setwarp`:
  * Default: op
  * Description: Create/update a warp
* `essentials.setworth`:
  * Default: op
  * Description: Sets the worth of an item
* `essentials.sign`:
  * Default: false
  * Description: Allow to manage special signs
  * Children Nodes:
    * `essentials.sign.break`:
      * Default: false
      * Description: Allow to remove special signs
      * Children Nodes:
        * `essentials.sign.break.free`:
          * Default: op
          * Description: Allow to remove Free signs
        * `essentials.sign.break.gamemode`:
          * Default: op
          * Description: Allow to remove Gamemode signs
        * `essentials.sign.break.heal`:
          * Default: op
          * Description: Allow to remove heal signs
        * `essentials.sign.break.kit`:
          * Default: op
          * Description: Allow to remove kit signs
        * `essentials.sign.break.repair`:
          * Default: op
          * Description: Allow to remove repair signs
        * `essentials.sign.break.time`:
          * Default: op
          * Description: Allow to remove Time signs
        * `essentials.sign.break.teleport`:
          * Default: op
          * Description: Allow to remove Teleport signs
        * `essentials.sign.break.warp`:
          * Default: op
          * Description: Allow to remove Warp signs
    * `essentials.sign.color`:
      * Default: op
      * Description: Allow to create colored signs
    * `essentials.sign.create`:
      * Default: false
      * Description: Allow to create special signs
      * Children Nodes:
        * `essentials.sign.create.free`:
          * Default: op
          * Description: Allow to create Free signs
        * `essentials.sign.create.gamemode`:
          * Default: op
          * Description: Allow to create Gamemode signs
        * `essentials.sign.create.heal`:
          * Default: op
          * Description: Allow to create Heal signs
        * `essentials.sign.create.kit`:
          * Default: op
          * Description: Allow to create Kit signs
        * `essentials.sign.create.repair`:
          * Default: op
          * Description: Allow to create Repair signs
        * `essentials.sign.create.time`:
          * Default: op
          * Description: Allow to create Time signs
        * `essentials.sign.create.teleport`:
          * Default: op
          * Description: Allow to create Teleport signs
        * `essentials.sign.create.warp`:
          * Default: op
          * Description: Allow to create Warp signs
    * `essentials.sign.use`:
      * Default: false
      * Description: Allow to use special signs
      * Children Nodes:
        * `essentials.sign.use.free`:
          * Default: op
          * Description: Allow to use Free signs
        * `essentials.sign.use.gamemode`:
          * Default: op
          * Description: Allow to use Gamemode signs
        * `essentials.sign.use.heal`:
          * Default: op
          * Description: Allow to use Heal signs
        * `essentials.sign.use.kit`:
          * Default: op
          * Description: Allow to use Kit signs
        * `essentials.sign.use.repair`:
          * Default: op
          * Description: Allow to use Repair signs
        * `essentials.sign.use.time`:
          * Default: op
          * Description: Allow to use Time signs
        * `essentials.sign.use.teleport`:
          * Default: op
          * Description: Allow to use Teleport signs
        * `essentials.sign.use.warp`:
          * Default: op
          * Description: Allow to use Warp signs
* `essentials.spawn`:
  * Default: false
  * Description: Teleport to server's main spawn
  * Children Nodes:
    * `essentials.spawn.use`:
      * Default: true
      * Description: Teleport to server's spawn position
    * `essentials.spawn.other`:
      * Default: op
      * Description: Teleport others to the server's main spawn
* `essentials.sudo`:
  * Default: false
  * Description: Run a command as another player
  * Children Nodes:
    * `essentials.sudo.use`:
      * Default: op
      * Description: Run a command as another player
    * `essentials.sudo.exempt`:
      * Default: false
      * Description: Prevent from being Sudo'ed
* `essentials.suicide`:
  * Default: op
  * Description: Kill yourself
* `essentials.tpa`:
  * Default: true
  * Description: Request a player to teleport to its position
* `essentials.tpaccept`:
  * Default: true
  * Description: Accept a Teleport Request
* `essentials.tpahere`:
  * Default: true
  * Description: Request a player to teleport to your position
* `essentials.tpall`:
  * Default: op
  * Description: Teleport all the online players to you
* `essentials.tpdeny`:
  * Default: true
  * Description: Decline a Teleport Request
* `essentials.tphere`:
  * Default: op
  * Description: Teleport another player to you
* `essentials.tempban`:
  * Default: op
  * Description: Temporary bans a player
* `essentials.top`:
  * Default: op
  * Description: Teleport to the highest block above you
* `essentials.tree`:
  * Default: op
  * Description: Spawns a tree
* `essentials.unlimited`:
  * Default: false
  * Description: Allow the player to place unlimited blocks
  * Children Nodes:
    * `essentials.unlimited.use`:
      * Default: op
      * Description: Access the /unlimited command
    * `essentials.unlimited.other`:
      * Default: op
      * Description: Allow to enable unlimited placing of blocks to other players
* `essentials.update`:
  * Default: false
  * Description: Allow to update EssentialsPE to the latest available version, or to check if there is one available
  * Children Nodes:
    * `essentials.update.use`:
      * Default: op
      * Description: Allow to update EssentialsPE with the '/essentials update' command 
    * `essentials.update.notify`:
      * Default: op
      * Description: Get notified when a new version of EssentialsPE if found
* `essentials.vanish`:
  * Default: false
  * Description: Hide yourself or another player
  * Children Nodes:
    * `essentials.vanish.use`:
      * Default: op
      * Description: Hide yourself from other players
    * `essentials.vanish.other`:
      * Default: op
      * Description: Hide other players
    * `essentials.vanish.pvp`:
      * Default: op
      * Description: Let you attack other players while you're vanished
* `essentials.warp`:
  * Default: false
  * Description: Teleport to a warp
  * Children Nodes:
    * `essentials.warp.use`:
      * Default: true
      * Description: Teleport to a warp
    * `essentials.warp.other`:
      * Default: op
      * Description: Teleport other players to a warp
* `essentials.whois`:
  * Default: true
  * Description: Display information about a player
* `essentials.world`:
  * Default: op
  * Description: Teleport to another world
* `essentials.worth`:
  * Default: true
  * Description: Get the price of an item