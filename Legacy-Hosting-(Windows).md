Hosting a Legacy server is pretty simple, there's little configuration involved and most of the hard part is making sure your ports are forwarded correctly.

## Set a Static IP

Some might say it's optional, I do it because it just works for me. So if you are using Windows 10/11 the setup should be pretty much the same.

Open **Command Prompt** and type **ipconfig**, press enter. This should show you your local ip. Make note of this, you'll need it in a minute.

Now go to the Control Panel>Network and Sharing Center>Change Adapter Settings. Right click your current network connection (Ethernet/Wifi) and click Properties.

In here, scroll until you see Internet Protocol Version 4 (TCP/IPv4) click it and go to Properties.

Select Use the following IP address and type in the IPv4 address and subnet mask you found earlier in the Command Prompt followed by the default gateway.

In the DNS field, use whichever DNS you prefer. Here I will list Google's DNS but you can use Cloudflare or any others.

Preferred DNS Server: 8.8.8.8  
Alternate DNS Server: 8.8.4.4  

Once you've set this all up, you can click Ok and close these windows.

## Port Forwarding
We'll start with port forwarding on the computer, then onto the modem/router itself.

### Windows Port Forwarding
Open **Windows Defender Firewall with Advanced Security** and click on Inbound Rules then in the Actions tab click New Rule.

In the window that pops up, select Port as the Rule Type. Then click Next. It'll ask for TCP or UDP Protocol. You can start with UDP for now and if you need it you can repeat these steps for TCP later. Then you enter in the ports your server will be hosted on. By default, this is 7777. If you host multiple servers, you might want to use a range, like 7777-7780 for example. Once you are done here, press Next.

Select Allow the Connection, go Next. In Profile, just leave all of them Ticked, this means it'll apply whether your current network is set as Public or Private.

Give this rule a name and then your done.

### Network Port Forwarding
Now comes probably the hardest part of the whole guide. Port Forwarding on your modem/router.

First you'll need to go your modem/routers settings page. This is usually the Default Gateway IP you found earlier in the Command Prompt typed into a browser. You will need the login details, which if unchanged should usually be found on modem/router itself.

Once you've logged in, find the Port Forwarding tab. It may have a different name depending on the device. Sometimes it's just called Forwarding or Virtual Servers. 

_Note: Port Triggering is different and not the same as Port Forwarding._

Once you've found the right page, you can enter in the ports you entered in earlier on your PC (aka. 7777 or 7777-7780 etc.). Make sure the Protocol is both if possible just in case you need it or just do UDP and then TCP after it. Enter in the Destination IP (or select the PC that you set the Static IP on) and then once it's configured to your liking you can save and close.

_**Note: It's also important to recognize some modems/routers don't allow Reverse NAT or "Hairpinning" this means that others may be able to join your server, but you might have difficulty joining as The Isle doesn't have a way to join through Direct IP.**_

## Installing The Server
There's a few ways to go about this. You can either install SteamCMD and install the server through that, or if you have Steam and own The Isle, then you can install the included **The Isle Dedicated Server** "tool" that comes with it. Both do the same, one is just simpler to install.

### Downloading SteamCMD
To install SteamCMD, simply head to the SteamCMD wiki's "[Downloading SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD)" section and download the .zip found under Windows.

Once downloaded extract the .zip somewhere easy to find and then launch SteamCMD. Let it update and then continue.

### Downloading the Dedicated Server Files through SteamCMD
In SteamCMD type 'login anonymous' and hit enter. Now you can either create the folder manually before doing this next bit so you know where you're putting it or let SteamCMD make the folder.

Type in Force_Install_Dir C:\TheIsleServer <- Change this to wherever you want it. 

Initially, upon pressing enter on this command it'll likely say nothing, but this is normal. You can move on to typing in **app_update 412680 -beta public**. This will begin installing The Isle Dedicated Server's files to the directory you chose. This is also the same command you use to update the server, although the Legacy Branch will likely never receive another update until Evrima is merged back into the Main/Legacy branch, replacing Legacy.

### Downloading the Dedicated Server Files through Steam
If you own The Isle and have Steam on your device, open Steam and go the library. Turn on the filter for tools and search for "The Isle Dedicated Server" click on it, click install and it should begin installing. Once it's fully installed you can right click on it and click "Browse Local Files" to find exactly where it's installed, then you should be able to continue with the rest of the guide as normal.

# Server Setup
Once all the files are installed you can head to the directory you created and should find everything you just installed here. Now you can move on to configuring the server to liking.
## MOTD
Legacy has an optional Message of the Day box that shows on players screens every time they join your server. Most people I think use this as a rules box or to advertise their servers Discord.

To enable this, simply head to the directory that you installed your server to _eg. C:\TheIsleServer_ and then go to **TheIsle>Saved** and create a **MOTD.txt** file here. If left empty, it will not show up, but once you enter in whatever you want in here it'll show up for each player that logs in.

## Configuring your Server
Now it's time to setup your server to make it stand out amongst the server list.

In the directory you installed your server to, go to TheIsle>Saved>Config>WindowsServer and edit the Game.ini.

_Note: If these folders and files are missing for you, you can just create them yourself. For the Game.ini you need to make sure you have File Extensions enabled in the File Explorer, then create the Game.ini as a text file and change the extension to .ini from .txt._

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
Now all you need is to be able to launch the server. For this you'll need to make sure you have File Extensions on. You can find this setting in either File Explorer, the Control Panel or just type in the windows search "folder" and select the one that says **Show Hidden Files And Folders**. In here, untick "Hide Extensions for known file types" hit Apply and you can move on to the next step.

You'll likely want this in the same directory as your server (or not choose wherever) so create a text file named **Server_Start.bat** (_changing the .txt to .bat_).

Edit this file now with notepad and enter the following:

```bat
@echo off
cls
echo Protecting isle server from crashes...
title The Isle Server - My Amazing Server
:TheIsle
echo (%time%) Checking for updates...
start /wait C:\steamcmd\steamcmd.exe +force_install_dir C:\TheIsleServer +login anonymous +app_update 412680 -beta public validate +quit
echo (%time%) isle server started.
start /wait C:\TheIsleServer\TheIsleServer.exe /Game/TheIsle/Maps/Landscape3/Isle_V3?Port=7777?MaxPlayers=100?game=Survival -log | set /P "="
echo (%time%) WARNING: isle server closed or crashed, restarting in 1 minute.
timeout /t 60
goto TheIsle
```
_**Note: Make sure you edit the above to suit your server. For example, the location of SteamCMD and your server, the ports you are hosting on, the Map and Gamemode and max amount of players you may also want different. So edit these before launching your server to ensure you don't have issues when attempting to start the server.**_

As mentioned above, you can change the Map, Gamemode and how many players can join your server.

## The current maps available are:
* /Game/TheIsle/Maps/Landscape3/Isle_V3
* /Game/TheIsle/Maps/Developer/DV_TestLevel
* /Game/TheIsle/Maps/Thenyaw_Island/Thenyaw_Island

## Current Gamemodes Available:
* Survival
* Sandbox
* ~~Progression~~ _Long since removed. o7_

### Small Explanation of what's inside the .bat
You might be wondering what **| set /P "="** does. What it does is makes it so you don't have to press anything if the server ever crashes, it'll just restart on it's own. Which is another thing, this specific .bat will make it so you don't have to deal with the server being offline, you can set how long the timeout is before it restarts if it ever crashes/closes and it'll check for updates, and then start the server all on it's own.

Also when you launch your server you should see 2 windows (after steamcmd checks for updates for your server) if you have -log included, the .bat file and the actual server log window. Closing the server log window will stop the server, and closing the .bat window will stop automatic restarts/updates until you reopen it.

## Shortcut Launch

This is another way you might choose to launch the server, though you are limited by a character limit within the shortcut itself so it's not exactly ideal but is simpler.

To launch the server this way, go to the directory you installed the server and find TheIsleServer.exe. Right click it and create a shortcut, either to the desktop or anywhere. Go to this shortcuts Properties and look at "Target:" which is where you will put the commands to start the server with. Insert the following after the location portion of the text box:

```/Game/TheIsle/Maps/Landscape3/Isle_V3?Port=7777?MaxPlayers=100?game=Survival -log | set /P "="```

Make sure you change the Ports, Map and Gamemode to your liking and click Ok. Then you just double click this shortcut to launch the server.
This way does not get automatic updates or automatic restarts since you're missing the space in the field for it but this is a nice simple way to make sure it's working.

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