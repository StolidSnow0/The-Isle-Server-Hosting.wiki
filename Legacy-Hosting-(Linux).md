Hosting a Legacy server on a Linux machine is not *officially* possible, but using Wine and some slightly different commands in steamcmd you can host a legacy server with no problems. This guide will specifically be going over how to do this with an Ubuntu 24.04 based OS so adjust some steps as needed.

# Port Forwarding
Let's start as always, with the port forwarding.

## Port Forwarding in the Terminal
Open the Terminal and type 
```
sudo ufw allow 7777
sudo ufw allow 7778
sudo ufw allow 27015
sudo ufw allow 27016
```
Once done, you can close the terminal and move on to forwarding the ports on your modem/router.

## Network Port Forwarding
Go to your modem/routers settings page. If you don't know how to get there, type `ip route` into the terminal and where it says Default via the number next to that should be what you type into your browsers address bar to get there.

Now once you've logged into your modem/router, find the Port Forwarding page. It may be named something different like Forwarding or Virtual Servers.

_Note: Port Triggering is different and not the same as Port Forwarding._

Once you've found the page, you can enter in the same ports you chose to forward earlier. The protocol should be UDP/TCP (both) If you can't do both try just doing UDP then TCP as a different port mapping. Enter the Destination IP (aka. choose the machine hosting the server to open the ports for) and then save these settings. You can now close out of this once you've setup the ports.

_**Note: It's also important to recognize some modems/routers don't allow Reverse NAT or "Hairpinning" this means that others may be able to join your server, but you might have difficulty joining as The Isle doesn't have a way to join through Direct IP.**_

# Installing the Server
The easiest way is to already have the server files from a Windows server you already had, but if you don't already have this it's still pretty easy to download the server on Linux, with a few extra commands.

## Downloading SteamCMD
To install SteamCMD, simply head to the SteamCMD wiki's "[Downloading SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Linux)" section and follow the instructions for downloading it on your specific distro.

## Downloading the Dedicated Server Files through SteamCMD
in SteamCMD type `Force_Install_Dir /home/youruser/serverlocation` <- Change this to where you want to install the server.

Nothing should appear once you press Enter. Now type in `login anonymous`.

Now, since Legacy doesn't have a Linux version you'll need to download the Windows version of the files. To do this, type `@sSteamCmdForcePlatformType windows` which should now enable you to download the Windows version of the server files by typing `app_update 412680 -beta public`.

If you check the folder you downloaded the files to and look in TheIsle>Content>Paks and you see a bunch of PakChunks then double check you added `-beta public` to the end of `app_update 412680` since it seems to default to the Evrima branch now.

Once you see `Success! App '412680' fully installed.` you can close out of SteamCMD.

# Server Setup
Once all the files are installed you can head to the directory you created and should find everything you just installed here. Now you can move on to configuring the server to liking.
## MOTD
Legacy has an optional Message of the Day box that shows on players screens every time they join your server. Most people I think use this as a rules box or to advertise their servers Discord.

To enable this, simply head to the directory that you installed your server to and then go to **TheIsle>Saved** and create a **MOTD.txt** file here. If left empty, it will not show up, but once you enter in whatever you want in here it'll show up for each player that logs in.

## Configuring your Server
Now it's time to setup your server to make it stand out amongst the server list.

In the directory you installed your server to, go to TheIsle>Saved>Config>WindowsServer and edit the Game.ini.

_Note: If these folders and files are missing for you, you can just create them yourself._

## Game.ini
Below is a preset you can copy into your Game.ini file if you wish. This is all the configuration that is available in the Legacy version of The Isle. Give your server a name, choose if you want fall damage, name tags, whether you want global chat or not etc. This example file is also available in the repo [here](https://github.com/StolidSnow0/The-Isle-Server-Hosting/blob/main/Legacy/Config/Game.ini).
```ini
[/script/theisle.igamesession]
ServerName=My Amazing Server ; The name of the server to show in the Server List.
bServerGlobalChat=true ; Enables/Disables Global Chat in the server. When disabled, only Group and Local chats may be used.
bServerNameTags=true ; When enabled, Name Tags will appear above nearby players heads.
bServerGrowth=true ; Allows the players dinosaur to grow. In Sandbox if this is enabled, a player logging in as an Adult, Juvie or Hatchling dinosaur will start from the beginning of their respective growth stage. Once they've reached the full extent of the growth stage, they no longer progress. When disabled, they will just be the full growth of the respective stage upon spawning in.
bServerFallDamage=true ; Controls whether players will take fall damage in the server.
bServerAllowTurnInPlace=true ; Controls the ability for the player to turn in place (aka. Alt Turn) in the server.
bServerAllowReplayRecording=true ; Allow/Deny players to do Replay Recordings on the server.
ServerDeadBodyTime=200 ; How many seconds before corpses/bodies despawn.
ServerRespawnTime=30 ; Time to wait in seconds before player is allowed to respawn (Sandbox)
ServerLogoutTime=60 ; Time to wait before player can safely log out of the server.
ServerDiscord= ; Input is taken but button is removed in-game. Add it to the MOTD or name instead.
ServerAdmins= ; Enter the STEAMID64 of the player you want to be an admin. Repeat this for each player.
ServerAdmins=

[/script/theisle.igamemode]
DisabledDinosaurs= ; Enter the 'Character Class' of the dinosaur(s) you wish to disable. Repeat for each Dinosaur. (e.g. entering UtahAdultS will remove it from the selection screen.)
DisabledDinosaurs=
```
Save the Game.ini once you've configured it to your liking and then you're almost done.

# Launching the Server
Now for the interesting bit, there's most likely a better way to do this but this is how I managed to get it working for my servers.

## Launch using Lutris
Download Lutris and open it. Then click on the + icon and `Add Locally Installed Game`. Give it a name and set the runner as `Wine (Runs Windows Games)`. 

Now go to the `Game Options` tab and set the Executable as the one in the server folder `.../TheIsle/Binaries/Win64/TheIsleServer-Win64-Shipping.exe`.

In Arguments you'll do *almost* the same as you would on Windows except you may need to swap Port and QueryPort's numbers. No idea why but for me it only began working once I set Port=27015 and QueryPort=7777 (usually Port=7777 QueryPort=27015) so the full commandline should look something like this `/Game/TheIsle/Maps/Landscape3/Isle_v3?Port=27015?QueryPort=7777?MaxPlayers=100?Game=Sandbox -log | set P "="`

You can change the Map, Gamemode and how many players can join your server.

### The current maps available are:
* /Game/TheIsle/Maps/Landscape3/Isle_V3
* /Game/TheIsle/Maps/Developer/DV_TestLevel
* /Game/TheIsle/Maps/Thenyaw_Island/Thenyaw_Island

### Current Gamemodes Available:
* Survival
* Sandbox
* ~~Progression~~ _Long since removed. o7_


Set the Wine Prefix to `/home/youruser/Games/TIServers` <- Change to where you want it.

_Note: You may need to play around with the Ports if it isn't working for you. You may also need to install Steam into that prefix (the folder the server is in) if the SteamAPI is still failing when using different ports._

Then go to `Runner Options` and set the Wine Version as `Proton Experimental`. If you don't have this, make sure Steam is installed and you've installed Proton Experimental or any other Proton. You could probably also use Proton Plus to install whatever Proton you want.

Click `Save` once you are done and then click `Play`. The log should appear and if all went well there should be no warnings about `SteamAPI Failed to Initialize`. 

If there are, try different ports and make sure Steam is installed in the same wine prefix using Lutris's `Search Lutris Website for Installers`. You may only need Steam in general or from Lutris in the Prefix, I am unclear which exactly if needed at all so try the Ports first, then move on to Steam on the system and then Steam in the Prefix in Lutris.

# Info: Game.ini
Setting | Setting {Value} & Description | 
--- | --- 
ServerName= | {My Amazing Server} This will be the name of your server that will show up in the server list.
bServerGlobalChat= | {true/false} When enabled, this will allow players to communicate with everyone in the server. When disabled, players will only be able to speak in Local Chat and Group Chat to Dinos of the same species.
bServerNameTags= | {true/false} With this setting set to true, all players will have their name tags and profile pictures above their head. When disabled, only players in a group can see each others name tags.
bServerGrowth= | {true/false} When enabled, this allows players to grow from Hatchling/Juvie to Adult. When false, players will choose their character and spawn in fully grown without needing to passively grow.
bServerFallDamage= | {true/false} When set to true, players will take fall damage from certain heights.
bServerAllowTurnInPlace= | {true/false} Controls the ability for the player to turn in place (aka. Alt Turn) in the server.
bServerAllowReplayRecording= | {true/false} When set to true, players will be allowed to record replays in your server.
ServerDeadBodyTime= | {Value} How many seconds before corpses/bodies despawn.
ServerRespawnTime= | {Default Value: 30} This setting determines how long before a player is allowed to respawn. (Sandbox Only)
ServerLogoutTime= | {Default Value: 60} This setting determines how long before a player can safelog. If a player logs out before this timer completes, their dinosaur will stay in the server for some time.
ServerDiscord= | {invitecode} Entering in a discord invite code here will allow players to join your discord server when they click the Discord button on the server list. Note: This setting only requires the invite code, not the whole discord.gg link.
ServerAdmins= |	{steamID64} Entering in a players Steam ID into this will give them access to admin commands, and a yellow name. Multiple admins can be added by adding multiple of this setting under each other.
DisabledDinosaurs= | {DinoCode} Entering in the code of a dinosaur here will disable them from the playable characters list. (Example: Entering "UtahAdultS" will disable the Adult Utah from being selected.) Multiple dinosaurs can be disabled by entering multiple of this setting under each other.