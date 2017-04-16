-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Have you ever had players complain that they spent a lot of $$$ on your server store and when they received the item(s) they bought they got killed or died and someone else took those items and they never end up getting them back.

I'm sure you have probably had that happen.

The idea behind ClaimDonation is that any commands that would be run straight from your store are now run when the player runs a command!

How this works is in your store instead of just giving the player the item straight away. For example: /give {name} diamond 64. You instead log the command in a waiting list. This command will then be executed by the player when they wish using: /claimdonation claim <therename>!

This allows a player to donate and then claim his/her donation items or ranks when they want. This is hand as the player may be in a PvP match or may die when they relieve there donation items which means they lose them. Instead here they can continue what they were doing and then claim the items later!


Has been tested on 1.11.2 and 1.10 but should work on older versions!

WARNING: IF YOUR SERVER CRASHES ANY UNCLAIMED ITEMS WILL BE LOST AND WILL NO LONGER EXIST OR BE ABLE TO BE CLAIMED! THIS WILL BE FIXED IN THE FUTURE!

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
View the code on GitHub!


Got a problem?
Just make a issue on the GitHub and ill get right back to you!
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

How to Use/Install:
Well its incredibly easy!
Download the plugin. Either drag and drop it into your servers plugins folder or copy and paste it!
If your using a hosting company go to their file access and find the plugins folder on there and upload this plugin to it.

Then simply either reload your server (/reload) or restart your server (/restart) and then customise the messages to fit your needs!
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Commands & Permissions:

COMMAND                                                   - PERMISSION
/cd for shorter use!
/claimdonation                                               - cd (Enabled by default)
/claimdonation claim <player>                       - cd.claim
/claimdonation add <player> <command>    - cd.add
/claimdonation remove <player> <number>  - cd.remove
/claimdonation list <player>                           - cd.list
/claimdonation reload                                     - cd.reload
/claimdonation inv                                          - NO PERMISSION
/claim                                                             - cd.claim
/add <player> <command>                           - cd.add
All commands!                                               - cd.*
Admin Perm for claim, add,remove               - cd.admin
Ability to remove GUI Items                           - cd.gui.remove

For the add the <command> can be any command that you can run on your server that can be run through the CONSOLE! DO NOT INCLUDE A / (Forward Slash) or the command will not be run when claimed!
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Example:
In your store instead of having:
/give {name} diamond 64 (PLEASE NOTE SOME STORES DONT USE {NAME} AND MAY USE ANOTHER PLACEHOLDER!) THIS EXAMPE WAS FOR BUYCRAFT!


You would use:
/claimdonation add {name} give {name} diamond 64


Or for other commands:

/claimdonation add {name} pex user {name} group set VIP

Or:
/claimdonation add {name} broadcast I just got a new rank!

Remove Example:
If command I type /cd list NoahNok it may respond with:
Commands:
1. give NoahNok stone
2. kim NoahNok gah

The second command is wrong, to remove it you would use:
/claimdonation remove NoahNok 2 as 2 is the second command!
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# ClaimDonation is (C) Copyright Noah Hollowell and may be redistributed but NOT SOLD!
# %player% and %command% are placeholders and can only be used in SUBCMD_INCORRECT and PLAYER_OFFLINE
# If you translate the config into another language (all of this bit and below) please can you send me a copie so I can support other languages!
# Best to message me on Spigot or leave a comment on the plugins page saying that you have done this!
#
# About the 'players:' section
# Players will always be empty apart from during a server restart! It will store any donations that have not been claimed before a restart and will save them here and then load them into the plugin and then clear this section!
# Claimed item data will not be saved upon a crash! I am working on a way around this!
#
# PLACEHOLDERS CAN ONLY BE USED IN CERTAIN MESSAGES:
# %player%: PLAYER_OFFLINE, PLAYER_COMMAND_LIST, PLAYER_COMMAND_LIST_HEADER, REMOVE_COMMAND_NONUMBER, COMMAND_REMOVED
# %command%: SUBCMD_INCORRECT, PLAYER_COMMAND_LIST, COMMAND_REMOVED
# %cmdnumber%: CAN ONLY BE USED IN: PLAYER_COMMAND_LIST
#
# UPDATE: 1.2.0 - REMOVE COMMAND ADDED, MESSAGES HAVE BEEN OPTIMISED TO BE LOADED AT THE START AND ON RELOADS AND NOT ACCESSED FROM THE FILE EVERY TIME!
# NEW MESSAGES, NEW PLACEHOLDER! %cmdnumber%


prefix: "&7&l[&b&lClaimDONATION&7&l] "
messages:
  BASE_COMMAND: "&cPlease use: /claimdonation <claim/add/remove/list/reload>"
  CLAIM_COMMAND: "&cPlease use: /claimdonation claim <player>"
  LIST_COMMAND: "&cPlease use: /claimdonation list <player>"
  REMOVE_COMMAND: "&cPlease use: /claimdonation remove <player> <number> Use /cd list <player> to view a players commands!"
  ADD_COMMAND: "&cPlease use: /claimdonation add <player> <command>"
  ADD_COMMAND_NO_COMMAND: "&cPlease specify a command! for the <command>!"
  SUBCMD_INCORRECT: "&cUnrecognised command: %command%"
  PLAYER_OFFLINE: "&cPlayer %player% &cis either offline or could not be found, This may cause errors, but will still function correctly!"
  PLAYER_NOITEM: "&cYou have no donation item(s) to claim!"
  PLAYER_CMD_ONLY: "This command can only be run a player!"
  DONATION_ITEM_ADDED: "&bA donation item was succesfully added!"
  NO_PERM: "&cYou are not allowed to use this command! Please ask a staff member about it for more info!"
  CONFIG_RELOAD: "&bConfig reloaded!"
  DONATION_CLAIM: "&bHere are your items and other things you bought! Thanks for donating!"
  QUICK_ADD_COMMAND: "&cPlease use: /add <player> <command>"
  PLAYER_COMMAND_LIST: "&7%cmdnumber%. &b%command%"
  PLAYER_COMMAND_LIST_HEADER: "&6%player%'s &bcurrent commands:"
  PLAYER_COMMAND_LIST_NOCMDS: "&6%player% &bhas no Donations/Commands set!"
  REMOVE_COMMAND_NONUMBER: "&cPlease provide the number of the command to remove! You can list them by typing: &d/claimdonation list &6%player%"
  NUMBERS_ONLY: "&cYou can only use numbers! Only numbers are accepted!"
  COMMAND_REMOVED: "&bRemoved command: &6%command% &bfrom &6%player%&d!"
  INV_DISBALED: "&cThe Inventory/GUI has been disabled! You cannot use it!"

toggles:
  INV_CLAIM: TRUE
  INV_REMOVE: TRUE
  INVENTORY: TRUE

players:


New Messages and Sections you need to add to you config with update 1.3.0:
PLAYER_CMD_ONLY: "This command can only be run a player!"


INV_DISBALED: "&cThe Inventory/GUI has been disabled! You cannot use it!"

toggles:
  INV_CLAIM: TRUE
  INV_REMOVE: TRUE
  INVENTORY: TRUE
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Features in Progress:
Protection against crashes to save data for unclaimed items.
Optional GUI
Command delays
Disable donations
/remove command
/list command
%command% placeholder
%player% placeholder for /cd add command to allow easier use!
/claim command to provide a shorter alternative
/add command for a shorter alternative to /cd add
Strikethrough = Complete
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Thanks for using my plugin and I hope you find it useful!
You can leave ideas for the plugin below and can also put your servers IP below if you use my plugin and I will display your IP somewhere above!

DISCLAIMER: This plugin uses Metrics! You can OPT out of this in your Plugin-Metrics folder in your plugins folder! This is only to collect Data about who is using my Plugin! No personal data is collected!

Has been tested on 1.11.2 and 1.10 but should work on older versions!

Thanks :):cool::D