YRPF provide a Lua API for write scripts in Lua that interact with the core Java plugin.  

## Import the YRPF Lua Interface  
In your script just put this line at the top of your file  
```lua
local yrpf = ImportPackage("yrpf")
```

## Functions List  
Get the player account :  
```lua
local account = yrpf.GetAccount(player)
```
Add ambiant sound **(You need to place the sound in packages/yrpf/sounds and in the package.json)** :  
```lua
yrpf.AddAmbiantSound(name, fileName, x,y,z, radius, volume)
```  
Send Toast (Type available: info, success, warn, error, default) : 
```lua
yrpf.SendToast(player, type, text)
```  
Add item in the inventory of the player
```lua
yrpf.AddItem(player, itemId, quantity)
```  
Add a restricted zone for a job
```lua
yrpf.AddRestrictedZone(jobId, sx, sy, sz, ex, ey, ez)
```  