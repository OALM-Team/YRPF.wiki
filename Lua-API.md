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
Add ambiant sound :  
```lua
yrpf.AddAmbiantSound(name, fileName, x,y,z, radius, volume)
```
