# Overview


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
