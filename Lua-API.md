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

Add a image resource
```lua
yrpf.AddImageResource(group, key, value)
Example:
yrpf.AddImageResource("worlditems", "605", "oalm/assets/605.png")
yrpf.AddImageResource("job", "icon_bottlemaker", "oalm/test1.png")
yrpf.AddImageResource("gamemap", "icon_glassmaker", "oalm/assets/icon_glassmaker.png")
--yrpf.AddMapMarker("glassmaker", "icon_glassmaker", 0, 0)
```  

Create a particle emitter
```lua
local particle = yrpf.CreateParticle(x, y, z, sx, sy, sz, radius, particle)
-- Ask to Talos the enumeration of particles i didnt have it too
``` 

Destroy a particle emitter
```lua
yrpf.DestroyParticle(particle)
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

Set the menu image
```lua
yrpf.SetMenuImage(menuId, imageUrl)

Example: 
    local menuId = yrpf.CreateMenu(player)
    yrpf.AddMenuItem(menuId, "Test Menu", "window.CallEvent(\"RemoteCallInterface\", \"PolicePlus:CheckPlate\");")
    yrpf.SetMenuImage(menuId, "oalm/test1.png")
    yrpf.ShowMenu(menuId)
``` 
Image sample : https://i.imgur.com/ynAj71j.png

Close the menu
```lua
yrpf.CloseMenu(player)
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

Spawn a wearable object
```lua
yrpf.SpawnWearableObject(modelId, animation, x, y, z, wx, wy, wz,
                                    wrx, wry, wrz, wsx, wsy, wsz, attachSocket)

Example:
local x,y,z = GetPlayerLocation(player)
local uuid = yrpf.SpawnWearableObject(514, "CARRY_IDLE", x, y, z, -40, 35, 0, -90, 0, 0, 1, 1, 1, "hand_r")
``` 

Delete a wearable object
```lua
yrpf.DeleteWearableObject(uuid)
``` 

Add job experience (for job check the yrpf folder you will see <JOBNAME>.json files in uppercase, you can use your custom job id too
```lua
yrpf.AddJobExp(player, job, exp)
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

On vehicle rental event : 
```lua
AddEvent("YRPF:JobAPI:OnVehicleRental", function(player, jobId, vehicleModelId, vehicleId)

end)
``` 

## Vehicle
Set the chest size for a vehicle model
```lua
yrpf.SetVehicleItemChestSize(modelId, size)
``` 

Create new layout instance for the trunk
```lua
yrpf.CreateVehicleStoreLayout(vehicleModelId)
``` 

Add a placement for a wearable object (identified by the modelId)
```lua
yrpf.AddVehicleStoreLayoutItemPlacement(vehicleModelId, modelId, index, x, y, z, rx, ry, rz, sx, sy, sz)
``` 

## Player
Add/remove bank money (amount can be negative)
```lua
yrpf.AddBankMoney(player, amount)
``` 

## Inventory
Create a new chest
```lua
local chestId = yrpf.CreateChest(weight)
``` 

Open the chest for the player
```lua
yrpf.OpenChest(player, chestId)
``` 

Add a new item in the chest
```lua
yrpf.AddChestItem(chestId, templateId, amount)
``` 

Remove a item in the chest
```lua
yrpf.RemoveChestItem(chestId, templateId, amount)
``` 

Get all items in the chest
```lua
local items = yrpf.GetChestItems(chestId)
``` 

## WUI
Create a new WorldUI (WUI)
Type available : **wProgressBar**, **wImageContainer**
```lua
local wuiID = yrpf.CreateWUI(x, y, z, rx, ry, rz, width, height, type)
``` 

Destroy WUI
```lua
yrpf.DestroyWUI(wuiID)
``` 

Set the progress for a **wProgressBar**
```lua
yrpf.SetProgressWUI(wuiID, progress)
``` 

Set the image url for a **wImageContainer**
```lua
yrpf.SetImageWUI(wuiID, imageUrl)
``` 
