Evrima is the latest version of The Isle, and while it's under a Beta branch it's basically the current game. Here's how to setup an Evrima Server on Linux. I will be using an Ubuntu based distro in most examples so change what you need if necessary depending on your distro.

# Port Forwarding

Open the Terminal and type
```
sudo ufw allow 7777
sudo ufw allow 7778
sudo ufw allow 8888
sudo ufw allow 10000
sudo ufw allow 27015
sudo ufw allow 27016
```
Now close the terminal and move on to opening these same ports on your modem/router.

## Network Port Forwarding
Go to your modem/routers settings page. If you don't know how to get there, type ip route into the terminal and where it says Default via the number next to that should be what you type into your browsers address bar to get there.

Now once you've logged into your modem/router, find the Port Forwarding page. It may be named something different like Forwarding or Virtual Servers.

*Note: Port Triggering is different and not the same as Port Forwarding.*

Once you've found the page, you can enter in the same ports you forwarded earlier. The protocol should be UDP/TCP (both) If you can't do both try just doing UDP then TCP as a different port mapping. Enter the Destination IP (aka. choose the machine hosting the server to open the ports for) and then save these settings. You can now close out of this once you've setup the ports.

_**Note: It's also important to recognize some modems/routers don't allow Reverse NAT or "Hairpinning" this means that others may be able to join your server, but you might have difficulty joining as The Isle doesn't have a way to join through Direct IP.**_

# Installing the Server
You can install the server files directly from Steam itself or you can do it through SteamCMD. People usually do it through SteamCMD but honestly I don't think it matters since it's coming from the same place.

## Downloading SteamCMD
To install SteamCMD, simply head to the SteamCMD wiki's "[Downloading SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD#Linux)" section and follow the instructions for downloading it on your specific distro.

## Downloading the Dedicated Server Files through SteamCMD
in SteamCMD type `Force_Install_Dir /home/youruser/serverlocation` <- Change this to where you want to install the server.

Nothing should appear once you press Enter. Now type in `login anonymous` and then type `app_update 412680 -beta evrima validate` and wait for the server to fully download.

Once it's fully downloaded you should see `Success! App '412680' fully installed.` and you can close out of SteamCMD.

_Note: You will use this same set of commands to update the server each time Evrima receives an update._

## Downloading the Dedicated Server Files through Steam

If you own The Isle and have Steam on your device, open Steam and go the library. Turn on the filter for tools and search for "The Isle Dedicated Server" click on it. Before you install it, right click on it and go to Properties. Then click 'Game Versions & Betas' then select Evrima. Now close that and click install. Once it's fully installed you can right click on it and click "Browse Local Files" to find exactly where it's installed, then you should be able to continue with the rest of the guide as normal. Steam should update this automatically without the need to use SteamCMD each update.

# Server Setup
Once all the files are installed you can head to the directory you created and should find everything you just installed here. Now you can move on to configuring the server to liking.

## Configuring your Server

Time to configure your server to your liking. Unlike Legacy, Evrima has so much more customization.

In the directory you installed your server, go to TheIsle>Saved>Config>LinuxServer and create a text file named Game.ini if one doesn't already exist.

## Game.ini
Open Game.ini up in a text editor and paste the below example Game.ini in and configure it how you want. You can also refer to the [Game.ini](https://github.com/StolidSnow0/The-Isle-Server-Hosting/blob/main/Evrima/Config/Game.ini) file in the repo in case I forget to update the below example.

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
Create another file in TheIsle>Saved>Config>LinuxServer called Engine.ini and open it with your text editor and add the following:
```ini
[EpicOnlineServices]
DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW
DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8
```
This is required for your server to be properly setup and shown in the server list. Save and close it once you've put that in.

# Launching the Server
Now it's time to launch the server and make sure it's functional and setup how you want it.

In the folder where your server is located right click and `Open in Terminal`. If you can't do that, open terminal and type `cd /home/youruser/yourisleserverfolder` and then type 
```sh
./TheIsleServer.sh ?Port=7777 -ini:Engine:[EpicOnlineServices]:DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW -ini:Engine:[EpicOnlineServices]:DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8 -log
```

_Note: Make sure you change the port if you are using a different port to host the server on._

Now you should see the server log appear and if you've set it up correctly, should see it in game. You can ignore the `Steam API Failed to Initialize` message as that appears to be normal as of recent updates, since The Isle Evrima uses EOS (Epic Online Services) and no longer uses the Steam Online Subsystem.

## Creating a Service
This is essential if you want your server to restart if it crashes or if you restart the machine. Before continuing, make sure you close the server from earlier.

To create the service, open up the Terminal once more and type `sudo nano /etc/systemd/system/isle-evrima.service` _<-Change to what you want to call the service._ and then paste the following into it:

```
[Unit]
Description=Evrima The Isle Server
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=youruser
ExecStart=/usr/bin/env /home/youruser/serverfolder/./TheIsleServer.sh ?Port=7777 -ini:Engine:[EpicOnlineServices]:DedicatedServerClientId=xyza7891gk5PRo3J7G9puCJGFJjmEguW -ini:Engine:[EpicOnlineServices]:DedicatedServerClientSecret=pKWl6t5i9NJK8gTpVlAxzENZ65P8hYzodV8Dqe5Rlc8 -log


[Install]
WantedBy=multi-user.target
```
_**Note: Make sure to change the `User=` to the user you are using and the location of the server folder to where yours is.**_

Once you've entered that in, Press `Ctrl + X` and then press `Y` and `Enter` to Save.

Then type in `sudo systemctl daemon-reload` so the service can be recognized and then type in `systemctl start isle-evrima.service` _<- What you named the service._

Finally, type `systemctl enable isle-evrima.service` and now it'll auto restart if it crashes or if you restart the system.

You can check if the server/service is running by typing `systemctl status isle-evrima.service`.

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