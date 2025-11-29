# Overview
## I-Dino Pillars
There are four different types of pillars that you can fill in according to your own preferences. The base pillars are available in two versions: with and without colour selection.   

* Normal   
<img width="115" height="114" alt="Screenshot 2025-11-29 163709" src="https://github.com/user-attachments/assets/8e1fd430-24f1-4676-b1d3-47c1de6b46d7" />    
<img width="113" height="116" alt="Screenshot 2025-11-29 163747" src="https://github.com/user-attachments/assets/dbf8a3bc-46a9-4157-b0b1-48a5d344cfc2" />   

* Advance   
<img width="113" height="110" alt="Screenshot 2025-11-29 163809" src="https://github.com/user-attachments/assets/1d4750a0-a222-4343-9cd0-36c8f1fd034d" />   
<img width="115" height="116" alt="Screenshot 2025-11-29 163824" src="https://github.com/user-attachments/assets/1d923cbe-f7ca-4888-be4b-10f75d077897" />   

* Wild   
<img width="111" height="110" alt="Screenshot 2025-11-29 163903" src="https://github.com/user-attachments/assets/d348f459-8e78-4847-a226-ce6f6ff38e46" />   
<img width="114" height="110" alt="Screenshot 2025-11-29 163932" src="https://github.com/user-attachments/assets/d170a475-b027-494c-85d0-6b63b3f13f34" />     

* Event with color selection   
<img width="107" height="109" alt="Screenshot 2025-11-29 163947" src="https://github.com/user-attachments/assets/f5806666-4019-4a8e-b01a-3929754a18a4" />   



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
