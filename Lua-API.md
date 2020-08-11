YRPF provide a Lua API for write scripts in Lua that interact with the core Java plugin.  

## Import the YRPF Lua Interface  
In your script just put this line at the top of your file  
```lua
local yrpf = ImportPackage("yrpf")
```

## Functions List  
## Player
Get the player account :  
```lua
local account = yrpf.GetAccount(player)
```
Send Toast (Type available: info, success, warn, error, default) : 
```lua
yrpf.SendToast(player, type, text)
```  

## Sounds
Add ambiant sound **(You need to place the sound in packages/yrpf/sounds and in the package.json)** :  
```lua
yrpf.AddAmbiantSound(name, fileName, x,y,z, radius, volume)
```  

## Misc
Add a restricted zone for a job
```lua
yrpf.AddRestrictedZone(jobId, sx, sy, sz, ex, ey, ez)
```  

## I18n
Register a new key server/client side
```lua
yrpf.AddI18nKey(lang, key, value)
```  

Get a i18n key
```lua
yrpf.GetI18nForPlayer(player, key, param1 = nil, param2 = nil)
```  

## Items
Create a new items template  
*Note* : You will need to create i18n keys for the items
```lua
yrpf.CreateItemTemplate(id, name, desc, weight, picture, modelId, modelScale, foodValue, drinkValue, weaponId, ammoPerRecharge, maskId)
``` 
Example :  
```lua
yrpf.CreateItemTemplate(100001, "Vodka", "A la votre camarade !", 1, "yrpf_alcohol/cl/img/vodka.png", 508, 0.5, 0, 50, -1, -1, -1)
yrpf.AddI18nKey("fr", "item.name.100001", "Vodka")
yrpf.AddI18nKey("fr", "ui.item.desc_100001", "A la votre camarade !")
``` 
Add item into the inventory of the player
```lua
yrpf.AddItem(player, itemId, quantity)
```  

Remove item from the inventory of the player
```lua
yrpf.RemoveItem(player, itemId, quantity)
```  

Get item quantity from the inventory of the player
```lua
yrpf.GetItemQuantity(player, itemId)
```  

Use item event : 
```lua
AddEvent("YRPF:ItemAPI:OnUse", function(player, templateId, itemId)

end)
``` 
Example :  
```lua
AddEvent("YRPF:ItemAPI:OnUse", function(player, templateId, itemId)
    -- Vodka
    if templateId == 100001 or templateId == 100002 or templateId == 100003 then
        Delay(500, function()
            if GetPlayerArmor(player) < 15 then
                SetPlayerArmor(player, 15)
            end
            CallRemoteEvent(player, "YRPF:Alcohol:DrugsConsumeAlcohol",4)
        end)
    end
end)
``` 

## Generic Menu
Create a new generic menu  
```lua
local menuId = yrpf.CreateMenu(player)
``` 

Add a menu item  
```lua
yrpf.AddMenuItem(menuId, text, action)
``` 

Show the menu
```lua
yrpf.ShowMenu(menuId)
``` 

Example :  
```lua
local yrpf = ImportPackage("yrpf")

AddEvent("OnPackageStart", function()
    -- Add translations
    yrpf.AddI18nKey("fr", "plugin.citizen.show_id_card", "Montrer ma carte d'identité")
    yrpf.AddI18nKey("fr", "plugin.police.check_plate", "Vérifier la plaque")

end)

AddCommand("copmenu", function(player)
    local menuId = yrpf.CreateMenu(player)
    yrpf.AddMenuItem(menuId, yrpf.GetI18nForPlayer(player, "plugin.police.check_plate"), "window.CallEvent(\"RemoteCallInterface\", \"PolicePlus:CheckPlate\");")
    yrpf.ShowMenu(menuId)
end)
``` 

## Map
Create a new marker
```lua
local markerId = yrpf.AddMapMarker(type, icon, x, y)
``` 

Remove a marker
```lua
yrpf.RemoveMapMarker(markerId)
``` 

Example:
```lua
local id = yrpf.AddMapMarker("furnace", "icon_furnace", 0, 0)
Delay(10000, function()
    yrpf.RemoveMapMarker(id)
end)
``` 

## Job
Check if the player is whitelisted for a job
```lua
yrpf.IsJobWhitelisted(player, jobid)
``` 

Delete a wearable object
```lua
yrpf.DeleteWearableObject(uuid)
``` 

On wear a wearable object
```lua
AddEvent("YRPF:JobAPI:OnWearWearableWorldObject", function(player, modelId, uuid, x, y, z)

end)
``` 

On drop a wearable object
```lua
AddEvent("YRPF:JobAPI:OnDropWearableWorldObject", function(player, modelId, uuid, x, y, z)

end)
``` 

## Vehicle
Set the chest size for a vehicle model
```lua
yrpf.SetVehicleItemChestSize(modelId, size)
``` 