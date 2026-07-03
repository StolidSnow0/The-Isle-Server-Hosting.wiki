Evrima is a slightly different beast. Although a lot of the setup is mostly the same from Legacy, there's a few extra things that you will need to do to get setup.

# Static IP
Not 100% required but will make it easier to keep track of when you go forward the ports on your modem/router later.

## Finding your Local IP
To get started with this, open Command Prompt and type in "ipconfig". Take note of your IPv4 Address, the Subnet Mask and the Default Gateway as you will need these in a bit.

## Setting the Static IP
Open up the Network and Sharing Center and click on Change Adapter Settings. Right click Ethernet or Wifi depending on what your machine is currently using and click Properties. In the window that appears, scroll until you find Internet Protocol Version 4. Click on it and then go to it's Properties.

Click Use the following IP Address and enter the IPv4, Subnet Mask and Default Gateway from earlier.

For DNS click Use the following DNS server addresses and enter in your preferred DNS like Cloudflare or Google. I'll use Google's DNS but you can choose any. 

Preferred DNS: 8.8.8.8  
Alternate DNS: 8.8.4.4  

Once done, tick Validate settings upon exit and click Ok. If all is working well you can move on to the next step.

# Port Forwarding
Port forwarding allows your server to be seen and connected to. This is essential and mandatory if you want your server to be seen and connected to.

## Windows Port Forwarding
On the hosting machine, open up Windows Defender Firewall with Advanced Security (use the search box if you can't find it). In that window on the left side click Inbound Rules and then click New Rule. 

Set the Rule Type to Port, the Protocol to UDP (you can repeat this for TCP later) and set the port you will be hosting the server on. If you are hosting multiple servers you might want to set a range. The default port for The Isle Evrima is 7777 so you can enter that in if nothing is using that port. Otherwise if you plan on using a different port, set it as that. Click Next and select Allow The Connection. Next in Profile just leave them all ticked and Next once more. Name the Rule something like TheIsleHostUDP and save the rule.

You may have to repeat for TCP if required.

_**Note: You will need to repeat this step for any other ports your server might be using, since it wont just be the connection but Evrima also has Queue Ports (TCP), Rcon Ports (TCP) and the like so do this for those if you end up using those configs.**_

## Network Port Forwarding
Go to your modem/routers homepage. This is usually the Default Gateway you found in the Command Prompt earlier. Login and head to Port Forwarding. It may be named differently depending on your device. Some examples are Forwarding or Virtual Servers.

_**Note: Port Triggering is different from Port Forwarding and may not work the same way you need so make sure you are using Port Forwarding.**_

Once logged in and on the Port Forwarding page, Add in a new port mapping and enter in the ports you setup earlier, making sure the Destination IP or Host is set as that PC you set the Static IP for.

Do the same for your Queue Port and Rcon Port if used.

Once your done here, save and close the window. Once you setup your server it should show up without issue thanks to this.

# Installing the Server
You can install the server files directly from Steam itself or you can do it through SteamCMD. People usually do it through SteamCMD but honestly I don't think it matters since it's coming from the same place.
## Downloading SteamCMD
If you decide to install through SteamCMD you will need to go to the [SteamCMD website](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD) and install the Windows version.

Once it's downloaded extract it somewhere you'll remember and the launch the SteamCMD executable. It'll update and download fully, once it's done if it's still open continue, otherwise reopen it and continue.

### Downloading the Dedicated Server Files through SteamCMD
In SteamCMD type in '**login anonymous**' and hit enter.

Once you're logged in then type '**Force_Install_Dir C:\TheIsleServer**' _<-Change this to the directory you want to install the server to._

Press enter once you chosen the location and if nothing pops up after that then you've likely set it up correctly. Now you can download the server files from Steam by typing '**app_update 412680 -beta evrima**' That -beta Evrima is important since if you didn't include it you would be hosting on Legacy instead. Press enter let SteamCMD do it's magic. It'll install the files where you told it to. This same command can be used to update the server when a new update drops on the Evrima branch, just make sure you set the folder each time beforehand or it will install the server again in some default location.

### Downloading the Dedicated Server Files through Steam
If you own The Isle and have Steam on your device, open Steam and go the library. Turn on the filter for tools and search for "The Isle Dedicated Server" click on it. Before you install it, right click on it and go to Properties. Then click 'Game Versions & Betas' then select **Evrima**. Now close that and click install. Once it's fully installed you can right click on it and click "Browse Local Files" to find exactly where it's installed, then you should be able to continue with the rest of the guide as normal. Steam should update this automatically without the need to use SteamCMD each update. This may change how you setup your .bat file later since you wont need auto updates in the .bat file.

# Server Setup
Once all the files are installed you can head to the directory you created and should find everything you just installed here. Now you can move on to configuring the server to liking.

## Configuring your Server
Time to configure your server to your liking. Unlike Legacy, Evrima has so much more customization.

In the directory you installed your server, go to TheIsle>Saved>Config>WindowsServer and create a text file named Game.ini if one doesn't already exist. _You may need to disable '**Hide Extensions for known file types**' in File Explorer or Control Panel if you haven't got it enabled already._

## Game.ini
Open Game.ini up in a text editor (_notepad is fine_) and paste the below example Game.ini in and configure it how you want. You can also refer to the [Game.ini](https://github.com/StolidSnow0/The-Isle-Server-Hosting/blob/main/Evrima/Config/Game.ini) file in the repo in case I forget to update the below example.

_**Note: Also keep in mind the Ports below are the default ports the game uses. Make sure they are forwarded if you have them enabled, and if you change them here you need to change them wherever you forwarded them as well.**_

```ini
[/script/theisle.tigamesession]
ServerName=Evrima Server
MaxPlayerCount=100
bEnableHumans=false
MapName=Gateway
bQueueEnabled=true
QueuePort=10000
QueueJoinTimeoutSeconds=30 
QueueHeartbeatIntervalSeconds=8
QueueHeartbeatTimeoutSeconds=5
QueueHeartbeatMaxMisses=2
bServerPassword=false
ServerPassword="Password Here"
bRconEnabled=true
RconPassword="RCONPassword"
RconPort=8888
QueryPort=7777
bServerDynamicWeather=true
MinWeatherVariationInterval=600 //Set in seconds how often to switch weather
MaxWeatherVariationInterval=900 //Set in seconds how often to switch weather
ServerDayLengthMinutes=45
ServerNightLengthMinutes=20
bServerWhitelist=false
bEnableGlobalChat=false
bSpawnAI=true
AISpawnInterval=40
AIDensity=1
bEnableMigration=true //Disable/Enable Migrations, include Patrols and Mass
MaxMigrationTime=5400 //Assuming this is still meant to be here
SpeciesMigrationTime=10800 //Max time a species MZ stays active
bEnableMassMigration=true //Enable/Disable Mass migration
MassMigrationTime=43200 //Value is in seconds 12h - How often new mass migration is set
MassMigrationDisableTime=7200 // Value is in seconds 2h - How long a mass migration last once set
bEnablePatrolZones=true //Enable/Disable PatrolZone system
bEnableDiets=true //Enable/Disable diets, no more buffs
GrowthMultiplier=1
bServerFallDamage=true
bAllowRecordingReplay=true //Enable replays.
bSpawnPlants=true
PlantSpawnMultiplier=1 //Multiplies how many plants to spawn, rise this value to increase plant spawn amount
bEnableMutations=true
bUseRegionSpawning=true //Enable region spawn
bUseRegionSpawnCooldown=true //Enable region cooldown
RegionSpawnCooldownTimeSeconds=30 //Region cooldown max time.
Discord="https://discord.gg/INVITECODEHERE"
CorpseDecayMultiplier=1 //Multiplies how fast corpses decay to despawn - Reduce value to be faster

[/script/theisle.tigamestatebase]
AdminsSteamIDs=SteamID // SteamID64
WhitelistIDs=SteamID // Whitelist Steam64ID here
VIPs=SteamID //Skips the queue if the server is full.
AllowedClasses=Dryosaurus
AllowedClasses=Hypsilophodon
AllowedClasses=Pachycephalosaurus
AllowedClasses=Stegosaurus
AllowedClasses=Tenontosaurus
AllowedClasses=Carnotaurus
AllowedClasses=Ceratosaurus
AllowedClasses=Deinosuchus
AllowedClasses=Diabloceratops
AllowedClasses=Omniraptor
AllowedClasses=Pteranodon
AllowedClasses=Troodon
AllowedClasses=Beipiaosaurus
AllowedClasses=Gallimimus
AllowedClasses=Dilophosaurus
AllowedClasses=Herrerasaurus
AllowedClasses=Maiasaura
AllowedClasses=Triceratops
AllowedClasses=Allosaurus
AllowedClasses=Tyrannosaurus
AllowedClasses=Kentrosaurus

// List of all enabled mutations and values. Keep commented out to have all mutations enabled. Enabling any mutations means you must include all mutations you would like available on your server. Listed below are all modifiable mutations with default values. Altering these values may produce unstable gameplay.
// EnabledMutations=(MutationName=”Hemomania”,EffectValue=0.05)
// EnabledMutations=(MutationName=”Hematophagy”,EffectValue=0.25)
// EnabledMutations=(MutationName="Accelerated Prey Drive",EffectValue=0.1)
// EnabledMutations=(MutationName="Xerocole Adaptation",EffectValue=0.2)
// EnabledMutations=(MutationName=Hypervigilance,EffectValue=0.5)
// EnabledMutations=(MutationName=Truculency,EffectValue=0.2)
// EnabledMutations=(MutationName="Osteophagic,EffectValue"=0.15)
// EnabledMutations=(MutationName="Photosynthetic Regeneration",EffectValue=0.1)
// EnabledMutations=(MutationName="Cellular Regeneration",EffectValue=0.15)
// EnabledMutations=(MutationName="Advanced Gestation",EffectValue=0.5)
// EnabledMutations=(MutationName="Sustained Hydration",EffectValue=0.2)
// EnabledMutations=(MutationName="Enlarged meniscus",EffectValue=1)
// EnabledMutations=(MutationName="Efficient Digestion",EffectValue=0.2)
// EnabledMutations=(MutationName=Featherweight EffectValue=0.5)
// EnabledMutations=(MutationName=Osteosclerosis,EffectValue=0.2)
// EnabledMutations=(MutationName=Wader,EffectValue=0.25)
// EnabledMutations=(MutationName="Epidermal Fibrosis",EffectValue=0.15)
// EnabledMutations=(MutationName="Congenital Hypoalgesia",EffectValue=0.15)
// EnabledMutations=(MutationName="Photosynthetic Tissue",EffectValue=0.05)
// EnabledMutations=(MutationName=Nocturnal,EffectValue=0.05)
// EnabledMutations=(MutationName=Hydroregenerative,EffectValue=0.25)
// EnabledMutations=(MutationName="Increased Inspiratory Capacity",EffectValue=0.15)
// EnabledMutations=(MutationName=Hydrodynamic,EffectValue=0.15)
// EnabledMutations=(MutationName="Submerged Optical Retention",EffectValue=0.05)
// EnabledMutations=(MutationName="Infrasound Communication",EffectValue=0.5)
// EnabledMutations=(MutationName="Augmented Tapetum",EffectValue=0.5)
// EnabledMutations=(MutationName="Hypermetabolic Inanition",EffectValue=0.15)
// EnabledMutations=(MutationName="Tactile Endurance",EffectValue=0.5)
// EnabledMutations=(MutationName="Gastronomic Regeneration",EffectValue=0.1)
// EnabledMutations=(MutationName="Heightened Ghrelin",EffectValue=0.25)
// EnabledMutations=(MutationName="Prolific Reproduction",EffectValue=0.1)
// EnabledMutations=(MutationName="Enhanced Digestion",EffectValue=0.1)
// EnabledMutations=(MutationName="Reinforced Tendons",EffectValue=0.1)
// EnabledMutations=(MutationName="Multichambered Lungs",EffectValue=0.05)
// EnabledMutations=(MutationName=Reabsorption,EffectValue=1) ****** // Value must be 1 or remove from this list to disable it.
// EnabledMutations=(MutationName=Cannibalistic,EffectValue=1) ******// Value must be 1 or remove from this list to disable it.
// EnabledMutations=(MutationName="Barometric Sensitivity",EffectValue=1) ******// Value must be 1 or remove from this list to disable it.
// EnabledMutations=(MutationName="Social Behavior",EffectValue=1) *****// Value must be 1 or remove from this list to disable it.
// EnabledMutations=(MutationName="Traumatic Thrombosis",EffectValue=1) *****// Value must be 1 or remove from this list to disable it.
// EnabledMutations=(MutationName="Reniculate Kidneys",EffectValue=1) *****// Value must be 1 or remove from this list to disable it.

// Add the names of each AI class that should be disabled, one line for each.
// DisallowedAIClasses=Compsognathus
// DisallowedAIClasses=Pterodactylus
// DisallowedAIClasses=Boar
// DisallowedAIClasses=Deer
// DisallowedAIClasses=Goat
// DisallowedAIClasses=Seaturtle
```
Save the Game.ini once you've configured it to your liking and close it.

## Engine.ini
Create another file in TheIsle>Saved>Config>WindowsServer called Engine.ini and open it with your text editor and add the following:
```ini
[EpicOnlineServices]
DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW
DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8
```
This is required for your server to be properly setup and shown in the server list. Save and close it once you've put that in.

_**Note: If this is deleted randomly when starting or stopping your server you can also include this in the .bat instead.**_

# Launching the Server
Time to setup how you're going to launch the server. 

You can launch it from a shortcut, but will be heavily limited on what parameters you can set due to the character limit.

The other option is to launch it using a .bat file, which is the ideal way since you can format it nicely and have a lot of functionality inside.

Starting with the .bat launch you'll need to create a text file anywhere you want called Server_Start.bat. If you turned off Hide File extensions from earlier you should be able to replace the .txt with .bat.

Open it in your text editor now and enter the following:

```bat
@echo off
cls
echo Protecting isle server from crashes...
title The Isle Server - Your Server Name
:TheIsle
echo (%time%) Checking for updates...
start /wait C:\steamcmd\steamcmd.exe +force_install_dir C:\theisleserver +login anonymous +app_update 412680 -beta evrima validate +quit
echo (%time%) isle server started.
start /wait C:\theisleserver\TheIsleServer.exe ?Port=7777 -ini:Engine:[EpicOnlineServices]:DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW -ini:Engine:[EpicOnlineServices]:DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8 | set /P "="
echo (%time%) WARNING: isle server closed or crashed, restarting in 1 minute.
timeout /t 60
goto TheIsle
```
**Note: Make sure you change the location of the server, steamcmd and the ports to what you specifically have set yourself. If left unchanged your server wont start.**

You may also choose to add in ```/Game/TheIsle/Maps/Game/Gateway/Gateway``` before ```?Port=7777``` if using Map=Gateway in the Game.ini somehow fails to work for you.

This batch file will launch SteamCMD, check for updates, install said updates if there are any, and then start your server. The batch window will remain open along with the log window if you add -log after ```?Port=7777```. 

The log window if closed, will close the server, and the batch window if closed wont automatically restart the server if it crashes.

## Shorcut Launch
To launch the server this way, go to the directory you installed the server and find TheIsleServer.exe. Right click it and create a shortcut, either to the desktop or anywhere. Go to this shortcuts Properties and look at "Target:" which is where you will put the commands to start the server with. Insert the following after the location portion of the text box:

```?Port=7777 -ini:Engine:[EpicOnlineServices]:DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW -ini:Engine:[EpicOnlineServices]:DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8 | set /P "="```

Make sure you change the Port to your specific port you are using and click Ok. Then you just double click this shortcut to launch the server. This way does not get automatic updates or automatic restarts since you're missing the space in the field for it but this is a nice simple way to make sure it's working.

# Info: Game.ini
Setting | Setting {Value} & Description | 
--- | --- 
AdminSteamIDs= | {STEAMID64} Add admins to the server. To add more, just copy paste this under the first one and enter the other ID's. |
WhitelistIDs=	| {STEAM64ID} Allows you to whitelist specific players into the server, if enabled under GameSession. Should be empty if whitelist is disabled. |
VIPs= | {STEAMID64} Add VIPs to the server. To add more, just copy paste this under the first one and enter the other ID's. VIP players can skip the queue without having to be admin.
AllowedClasses= |	{DinoID} List of all enabled classes - can also be managed in Admin Panel in real time. (example: Dryosaurus)
ServerName=	| {My Server} Simply put, this is the name that will show up in the server list when searching for it.
MaxPlayerCount= |	{Value} Enter in the number of players you want to be able to connect to the server. (example: MaxPlayerCount=100) 100+ not recommended.
bEnableHumans= |	{true/false} Set to true if you want to run around with a flashlight and kick an animal.
bQueueEnabled= |	{true/false} This setting allows players to wait in queue for your server if it is full.
QueuePort= |	{Value} If bQueueEnabled is set to true, this is required to be set in order to use the queue feature. You are required to forward the port to use this feature. (Default Value: 10000)
bServerPassword= |	{true/false} When enabled, this setting adds a password to your server that will be required before being allowed to connect to it.
ServerPassword= |	{"Password"} This is related to the bServerPassword setting, with it set to true this will be the password required to enter your server.
bRconEnabled= |	{true/false} This will allow you to use Rcon on your server. (Default Value: true)
RconPassword= |	{xxxxxxxxxxxxxx} This will be the password required to login to Rcon. DO NOT give this out.
RconPort= |	{Value} This sets the port Rcon will use to connect to it. (Default Value: 8888)
bServerDynamicWeather= |	{true/false} Enabling this allows the dynamic weather system on the server. (Default Value: true)
MinWeatherVariationInterval= |	{Value} Set in seconds how often to switch weather. (Default Value: 600)
MaxWeatherVariationInterval= |	{Value} Set in seconds how often to switch weather. (Default Value: 900)
ServerDayLengthMinutes= |	{Default Value: 45} This setting determines the length of day on the server in minutes.
ServerNightLengthMinutes= |	{Default Value: 25} This setting determines the length of night on the server in minutes.
bServerWhitelist= |	{true/false} When set to true, this setting will enable server whitelisting. This will only allow players you specify to join the server. Add whitelist steam ids in GameStateBase section. (Default Value: false)
bEnableGlobalChat= |	{true/false} This setting determines whether you have Global Chat enabled on the server. (Default Value:false)
bSpawnAI= |	{true/false} This setting determines whether you have AI spawning in your server. (Default Value:true)
AIDensity= |	{Value} A multiplier that spawns more groups of AI the higher the number. (Default Value:1)
AISpawnInterval= |	{true/false} How frequent in seconds to check if AI should be spawned. (Default Value:40)
MapName= |	{MapName} This setting determines which map the server loads up in. (Example: Gateway)
bEnableMigration= |	{true/false} Choose if your server has migration zones enabled or not. (Default Value:true)
MaxMigrationTime= |	{X Seconds} How frequent migration zones change. (Default Value:5400)
SpeciesMigrationTime= |	{Value} Max time a species MZ stays active. (Default Value:10800)
bEnableMassMigration= |	{true/false} Enable/Disable Mass migration. (Default Value:true)
MassMigrationTime= |	{Value} Value is in seconds 12h - How often new mass migration is set. (Default Value:43200)
MassMigrationDisableTime= |	{Value} Value is in seconds 2h - How long a mass migration last once set. (Default Value:7200)
bEnablePatrolZones= |	{true/false} Enable/Disable PatrolZone system. (Default Value:true)
GrowthMultiplier= |	{Value} Universal multiplier for growth, putting this number too high will stop it from working. (stay below ~40) (Default Value:1)
bServerFallDamage= |	{true/false} This setting allows you to enable or disable fall damage on the server.
bAllowRecordingReplay= |	{true/false} This setting will allow players to record replays while they play in your server if set to true.
bSpawnPlants= |	{true/false} This setting will enable or disable plants being spawned on the map. Most likely plants refers to "bushes" and plants that herbivores eat. (Default Value: true)
PlantSpawnMultiplier= |	{Value} Multiplies how many plants to spawn, rise this value to increase plant spawn amount. (Default Value: 1)
bEnableMutations= |	{true/false} This setting will enable or disable mutations. (Default Value: true)
bEnableDiets= |	{true/false} Enable/Disable diets, no more buffs. (Default Value: true)
bUseRegionSpawning= |	{true/false} Enable/Disable the region menu when selecting a character.
bUseRegionSpawnCooldown= |	{true/false} Enable region cooldown.
RegionSpawnCooldownTimeSeconds= |	{Value in seconds (30)} Sets the region spawn cooldown in seconds before being able to select that region again.
Discord= |	{"Invite Link"} When people click the Discord button on your server, this will take them right to the linked Discord. (Example: Discord="https://discord.gg/INVITECODEHERE")