# Overview
> Pillars are not taken any damage and can only pick up its not possible to destroy or grind them. Also not craftable.  

## I-Dino Pillars
There are four different types of pillars that you can fill in according to your own preferences. The base pillars are available in two versions: with and without colour selection.   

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

### LevelUp (default ammo)
After selecting a status and firing at a dino with free LevelUp points, the selected status will be filled with the available LevelUp points. No ammon is used.

### ColorAmmo (not cratable or grindable)   
<img width="102" height="106" alt="Screenshot 2025-11-29 164001" src="https://github.com/user-attachments/assets/645416f6-7c4b-4b23-b032-c3583ae78594" />    
 
This ammo is only available with cheat. If the DinoGun is equipped with it, the color of a dino can be changed, but only for dinos that are in the same tribe.  

When GCM is activated, any dino can be colored.
***
# Settings
> To open the settings, you must have GCM on. You can access the settings from the multi-use of any pillar.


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

***    
# GameUserSettings.ini
All Options can be set ingame your ingame settings override the GUS options.   
The Options are all string values you have to set them in double quotes in case you do manually in GUS. 

For presetup your server instance you can use the following options:   

`[Idino]`   
`WebhookURL="yourWebhook"`      -> Set your webhook to get messages for created Dinos [string]   
`SettingsImportURL="yourURL"`   -> Must be raw. address to GitHub which contains specific pillar settings [string]   
`BaseImportURL="yourURL"`       -> Must be raw. address to GitHub which contains your Dino list [string]   
`CryoSelection="0 or 1"`        -> Switch to use 0= Vanilla Cryo or 1= Dino Depot Kryo [string]   
`CryoAsDefault="0 or 1"`        -> Switch to use 1= Cryo is default for User or 0= it isnt [string]    
