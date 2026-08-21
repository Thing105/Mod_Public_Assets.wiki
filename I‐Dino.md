# Overview
> Pillars are not taken any damage and can only pick up its not possible to destroy or grind them. Also not craftable.  

> Saddler are not grindable or craftable.  

## Saddler's
> There are two different types of pillars that you can fill in according to your own preferences.

Saddler are consumable items that allow you to select a Dino saddle. (If they have an Engramm Entrie)

## Saddler
<img width="70" height="76" alt="image" src="https://github.com/user-attachments/assets/1fceebdb-040d-4cc0-ae86-18db2d050cac" />

## Saddler+
<img width="67" height="73" alt="image" src="https://github.com/user-attachments/assets/cf36f09c-abbc-40a1-b71d-c2d24b971666" />

## Pillars
> There are four different types of pillars that you can fill in according to your own preferences. The base pillars are available in two versions: with and without colour selection.   

### Normal   
* Output= Tamed Dino (in any case also Alpha and Boss Dinos) with saddle when exist    
* Special Action= can spawn in Cryo
<img width="115" height="114" alt="Screenshot 2025-11-29 163709" src="https://github.com/user-attachments/assets/8e1fd430-24f1-4676-b1d3-47c1de6b46d7" />    
<img width="113" height="116" alt="Screenshot 2025-11-29 163747" src="https://github.com/user-attachments/assets/dbf8a3bc-46a9-4157-b0b1-48a5d344cfc2" />   

### Advance   
* Output= Tamed Dino (in any case also Alpha and Boss Dinos) with saddle when exist    
* Special Action= can spawn in Cryo
<img width="113" height="110" alt="Screenshot 2025-11-29 163809" src="https://github.com/user-attachments/assets/1d4750a0-a222-4343-9cd0-36c8f1fd034d" />   
<img width="115" height="116" alt="Screenshot 2025-11-29 163824" src="https://github.com/user-attachments/assets/1d923cbe-f7ca-4888-be4b-10f75d077897" />   

### Wild   
* Output= Wild Dino  
* Special Action= can spawn as Egg if possible
* Special Settings= You can disallow Egg output at all or for single dino, on tick MaxLevel dino spawns at Server max wild Level (according your difficulty)
<img width="111" height="110" alt="Screenshot 2025-11-29 163903" src="https://github.com/user-attachments/assets/d348f459-8e78-4847-a226-ce6f6ff38e46" />   
<img width="114" height="110" alt="Screenshot 2025-11-29 163932" src="https://github.com/user-attachments/assets/d170a475-b027-494c-85d0-6b63b3f13f34" />     

### Event with color selection   
* Output= Tamed Dino (in any case also Alpha and Boss Dinos) with saddle when exist    
* Special Action= can spawn in Cryo   
* Special Settings= You can set to neutered and/or baby output 
<img width="107" height="109" alt="Screenshot 2025-11-29 163947" src="https://github.com/user-attachments/assets/f5806666-4019-4a8e-b01a-3929754a18a4" />   
  
## DinoGun
> Craftable on Fabricator, Engramm can manually unlock on Level 48 cost 0 points per default.   
Engramm for advance Server Settings: `/I-Dino/EngramEntries/EngramEntry_DinoGun.EngramEntry_DinoGun`   
<img width="112" height="105" alt="Screenshot 2025-11-29 164015" src="https://github.com/user-attachments/assets/508c5de6-04ab-45fc-ace7-bc8ac508fc08" />      
   
The DinoGun have two different function depending on the ammo used.   

### LevelUp 
(default ammo)  
After selecting a status and firing at a dino with free LevelUp points, the selected status will be filled with the available LevelUp points. No ammon is used.

### Renamer
(default ammo)  
There are two possible modes (selectable via the DinoGun's multiuse function).
No ammon is used.

- Stats: Up to four stats can be set as dino names with base points and/or mutation. The stats to be displayed can be freely selected.
- Name: Up to 14 freely selectable names (maximum 24 characters) can be defined, which can then be selected via the multiuse function.

Settings can be configured in the context menu (right mouse button) in the player inventory on the DinoGun item under Setup.

### ColorAmmo
(not cratable or grindable)   
<img width="102" height="106" alt="Screenshot 2025-11-29 164001" src="https://github.com/user-attachments/assets/645416f6-7c4b-4b23-b032-c3583ae78594" />    
 
This ammo is only available with cheat. If the DinoGun is equipped with it, the color of a dino can be changed, but only for dinos that are in the same tribe.  
Find spawncode [here](https://github.com/Thing105/Mod_Public_Assets/wiki/I%E2%80%90Dino#spawncodes)   

When GCM is activated, any dino can be colored.
***
# Settings
> To open the settings, you must have GCM on. You can access the settings from the multi-use of any pillar.   
Basically there are to different kind of "Dinolist" both of them can be uploaded to GitHub for share within cluster:
1. Dinolist or Baselist -> that is a complete list on Dinos where you pick your dino on Admin direct spawn or in Pillar settings  
2. Pillarlist or Settinglist -> that list include all of your custom dinosettings for each pillar
3. Saddlerlist -> that list include all of your custom Saddlesettings.    

Other Settings like GitHub settings are only saved on particular server they will **NOT** send to GitHub.

## Pillar Settings   
> You can set for each Pillar your own possible dinos and preference for spawning and calculated Status values on spawn. Only added dinos will appear on create a dino on pillar.
* General: In the General Settings, you can set global settings that apply to the entire Pillar.  
* Add Dino:  This allows you to add dinos to the selection in the Pillar, and you can also add new dinos there.
* Clear: Empty your selection in the Pillar    
<img width="750" height="294" alt="Screenshot 2025-11-29 173131" src="https://github.com/user-attachments/assets/127377a7-da69-49c7-93fa-4f292e7316c4" />

### Dino Settings
> After adding a dino to the Pillar you can set settings on each dino also agains the General Settings.   
The Green Icon shows its a tameable dino ifs red is not tameable, the egg shows you can spawn as egg on Wild pillars.  
On the right side you can remove a single dino from selection.    
<img width="754" height="52" alt="Screenshot 2025-11-29 181637" src="https://github.com/user-attachments/assets/50b80079-82ab-4e06-80f7-fb29a8097206" />    
  
### Status Calculation Settings  
> The total number of status points may not exceed the total level minus one. Otherwise no dino will be spawned.   
> Settings for assigning status values can be configured for Normal, Advance and Event Pillar.
> In Wild Pillars, Qty. Stats can be used to define the number of prioritized stats.   

<img width="852" height="413" alt="Screenshot 2025-11-29 201901" src="https://github.com/user-attachments/assets/0be3916e-930d-4d6a-9341-6e08ac98cd68" />  
 
* Qty. Stats= Number of Dino statuses that can be selected. If 0, then no status can be selected.
* Selection max. points= Quantity assigned when selecting a status.
* Stages= The stages can be used to control a reduction after selecting a status. At chosen Stat specifies after how many selected statuses the stage takes effect, Reduce Points is the number by which the maximum points are reduced. The reduced value is then the new maximum points value.   

### Saddler Settings
> After adding a dino to the list you can set settings on each dino.

All available saddle engrams for the corresponding dino are displayed. The saddles can be duplicated for different values or removed.
If several saddles are available, the user can scroll through them when consuming the item.
Only if the checkbox next to ‘For Saddler Plus’ is selected will these be displayed in the Saddler+ UI. 
<img width="999" height="642" alt="image" src="https://github.com/user-attachments/assets/bc10341f-d100-4433-a94d-fd49761f3517" />
  
 
## Base Settings
> These settings apply to all settings. In addition to the basic settings, which can also be entered directly via the GUS, up to three presets can be predefined here. 
<img width="1202" height="596" alt="Screenshot 2025-11-29 231010" src="https://github.com/user-attachments/assets/6d604c3f-e927-4b4f-86e3-89d5fe98736e" />   

The presets in the red box in the image above allow you to save three different repositories or one repository and different folders or file names.  
With the upload, download and upload Dino List functions, your open settings are uploaded to GitHub even if they have not yet been saved.  
To set up your own repository, see [here](https://github.com/Thing105/Mod_Public_Assets/wiki/I%E2%80%90Dino#github-implementation).  
> To set the token, you must first press "Show".   

The "Set Import from Preset" button in the green box in the image above creates the raw link address to the corresponding commits from GitHub. These are read in at startup to apply the settings for the server/game state. No token is required to read them.    

> It may take a moment, approximately 5-10 minutes, for the uploaded content to be available via the raw address.   

The "Download" button downloads the settings from the current preset (red box at the top). No token is required for this, but the preset fields must be filled in correctly.   

> There are no delays when downloading directly via the user interface and enabled "with Header".
However, this is not possible on all dedicated servers.   

***

# Cryo selection
> You can find the selection for the cryo of your choice in the Base Settings.   
The following Cryos are currently supported:
* Vanilla Cryo
* Dinoball from Dino Depot [see here](https://www.curseforge.com/ark-survival-ascended/mods/dino-depot)

***

# GitHub implementation
You find on Base Settings the opportunity to connect with **your own public repo** on GitHub.  

> Please inform your self about using GitHub that is only a simple introduction for help you using the feature in my Mod.

1. Create your own GitHub account
2. Create a **public** repository 
3. _Optional create a Folder in your Branch_
4. Generate personal access Token -> https://github.com/settings/personal-access-tokens    
Check the experience default is very short time.   
Set Permission for your Token to your repo to that:
<img width="884" height="406" alt="tokenPermission" src="https://github.com/user-attachments/assets/a9dc307e-db3c-41cb-bc87-4dbcc615cbbf" />

> Public repo means that anyone can see what you commit there, but only with your account or a personal access token can anyone make changes. Be careful who you give your token to.

***


# Spawncodes
With GCM, you can get everything in the game except ColorAmmo, for which you need the spawn code.   
Here you will find the complete list of all spawn codes for your own use. 

> Normal
* `cheat GFI PrimalItemStructure_Idino_Normal 1 0 0`
* `cheat GFI PrimalItemStructure_Idino_Normal_Color 1 0 0`
> Advance
* `cheat GFI PrimalItemStructure_Idino_Advance 1 0 0`
* `cheat GFI PrimalItemStructure_Idino_Advance_Color 1 0 0`
> Wild
* `cheat GFI PrimalItemStructure_Idino_Wild 1 0 0`
* `cheat GFI PrimalItemStructure_Idino_Wild_Color 1 0 0`
> Event
* `cheat GFI PrimalItemStructure_Idino_Event 1 0 0`
> DinoGun
* `cheat GFI PrimalItem_WeaponDinoGun 1 0 0`
* `cheat GFI PrimalItemAmmo_DinoColor 1 0 0`
> Saddler
* `cheat GFI PrimalItem_Idino_Saddler 1 0 0`
> Saddler+
* `cheat GFI PrimalItem_Idino_SaddlerPlus 1 0 0`

***    
# GameUserSettings.ini
All Options can be set ingame your ingame settings override the GUS options.   
The Options are all string values you have to set them in double quotes in case you do manually in GUS. 

For presetup your server instance you can use the following options:   

`[Idino]`   
`WebhookURL="yourWebhook"`      -> Set your webhook to get messages for created Dinos [string]   
`SettingsImportURL="yourURL"`   -> Must be raw. address to GitHub which contains specific pillar settings [string]   
`BaseImportURL="yourURL"`       -> Must be raw. address to GitHub which contains your Dino list [string]
`SaddlerImportURL="yourURL"`    -> Must be raw. address to GitHub which contains your Saddler list [string]     
`CryoSelection="0 or 1"`        -> Switch to use 0= Vanilla Cryo or 1= Dino Depot Kryo [string]   
`CryoAsDefault="0 or 1"`        -> Switch to use 1= Cryo is default for User or 0= it isnt [string]     


***

# Blueprint paths   
> Normal
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Normal.PrimalItemStructure_Idino_Normal`
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Normal_Color.PrimalItemStructure_Idino_Normal_Color`
> Advance
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Advance.PrimalItemStructure_Idino_Advance`
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Advance_Color.PrimalItemStructure_Idino_Advance_Color`
> Wild
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Wild.PrimalItemStructure_Idino_Wild`
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Wild_Color.PrimalItemStructure_Idino_Wild_Color`
> Event
* `/I-Dino/PrimalItem/PrimalItemStructure_Idino_Event.PrimalItemStructure_Idino_Event`
> DinoGun
* `/I-Dino/Weapon/PrimalItem_WeaponDinoGun.PrimalItem_WeaponDinoGun`
* `/I-Dino/Weapon/PrimalItemAmmo_DinoColor.PrimalItemAmmo_DinoColor`
> Saddler
* `/I-Dino/PrimalItem/PrimalItem_Idino_Saddler.PrimalItem_Idino_Saddler`
> Saddler+
* `/I-Dino/PrimalItem/PrimalItem_Idino_SaddlerPlus.PrimalItem_Idino_SaddlerPlus`

# ScriptCommands  
There are two cheat commands in the mod:
> Admin Spawner: this allows you to generate a freely customisable dino, the available dinos depend on the Baselist
* `cheat ScriptCommand idino admin`
> Opening the settings takes you straight to the mod’s default settings
* `cheat ScriptCommand idino settings`
